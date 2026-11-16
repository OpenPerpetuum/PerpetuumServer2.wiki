# Graph Report - src  (2026-11-16)

## Summary
- 20765 nodes · 35073 edges · 2742 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `UnpackItems` - 3 edges
2. `ILootItemRepository` - 3 edges
3. `ChangeAmmo` - 3 edges
4. `IWeatherService` - 3 edges
5. `PackItems` - 3 edges
6. `RelocateItems` - 3 edges
7. `LootItemRepository` - 3 edges
8. `UnstackAmount` - 3 edges
9. `ListContainer` - 3 edges
10. `Perpetuum.RequestHandlers.FittingPreset` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, ZoneAddBlockingToLockedTiles(), UnSecure(), GetWeather(), GetRoamingMode(), ShutdownCancel(), Shutdown(), Perpetuum.Services.Channels.ChatCommands (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, TakeDamage(), StopMoving(), switch(), Build(), ApplyEffectPropertyModifiers(), ApplyPvPEffect() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteSuccessLogAllTargets(), WriteAllTargetsToSql(), TryAdvanceTargetGroup(), ToString(), SpawnRewardItems(), SetRewardDivider(), SetIssuerCorporationAndAllianceByConfigMission() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), CheckNickAndThrowIfFailed(), AddToWallet(), AddExtensionPointsBoostAndLog(), CorporationWallet(), CleanGameRelatedData() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, IsHostileFor(), IsDetected(), CheckPvp(), CheckDockingConditionsAndThrow(), CamouflageBonus(), CalculateTokensDrop(), ApplyInvulnerableEffect() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, LookUpPrimaryDefinitionOrSelectMineralDefinition(), Log(), KillRandomTarget(), ItemSupplyRandomTarget(), foreach(), FindArtifactRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, SetName(), SetColor(), SetMemberRole(), WriteRoleHistory(), WriteRenameHistory(), WriteMemberHistory() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, SetPinCode(), SetEnterBeamType(), SetOwner(), Update(), SetType() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, catch(), CanHandleMissionEvent(), AlarmSwitchZoneTarget(), DrillMineralZoneTarget(), CreateSubmitItemEventInfo(), DrillMineralEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), return(), ReadValueAsString(), ReadFloatBytes(), ReadFloat(), ReadEscapedStringArray() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetTransactionHistory(), GetSumExtensionPointsSpent(), GetSumExtensionPointsSpentByCharacter(), GetExtensionPointsCollected(), GetExperienceBoostingFactor(), GetEpForActivityHistory() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleLockTerrain(), HandleLocalChat(), HandleLoadAmmo(), HandleDeployItem(), HandleControlCommand(), foreach(), Factory() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, ResearchRandomTarget(), ResearchMissionTarget(), HarvestPlantRandomTarget(), HarvestPlantMissionTarget(), FindArtifactMissionTarget(), FetchItemRandomTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, InitConnected(), if(), GetProductionLevel(), GetPointExtensionBonus(), IsAlive(), IPBSProductionFacility (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, using(), while(), EnqueueProductionMissionTarget(), FacilityOnOff(), EnqueueNextRoundProduction(), GetRunningProduction(), GetProductionDescription() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, ICorporationManager, GetYellowPages(), GetJoinTime(), GetLeaveTime(), default(), CorporateInvites (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, UpdateWeightToSql(), TryMovePlayerOutOfRadius(), PBSFlattenTerrain(), PBSConnection(), IsOfflineOnReinforce(), IsPBSInRange(), GetNodeDefinitionByCapsule() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, ProcessQuantityOrSkip(), ProcessPrimaryQuantityAsNpc(), PostLoadedAsConfigTarget(), FilterWork(), CreateTargetInProgress(), GetRandomNpcMaximum(), GetRandomNpcAmountByLevel() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): Outpost.cs, IntrusionLogEvent, IntrusionEvent(), InsertIntrusionSiteMessageLog(), GetIntrusionStabilityLog(), GetIntrusionSiteStability(), GetIntrusionSiteInfo(), GetIntrusionProductionLog() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ScanMineral(), AdvanceTarget_ScanUnit(), AdvanceTarget_SubmitItem(), return(), ReadSuccessInfo(), PrepareInfoDictionary(), Perpetuum.Services.MissionEngine.MissionTargets (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, ForceDailyOffset(), Enter(), Exit(), DoReinforceEndCheck(), default(), DoEnter() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, return(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LookUpGrindAmount(), GetLocationById(), GetLocation(), GetLocationByEid(), GetCorporationPostFixByMissionCategory() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_rnd_point(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_harvest_plant(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_lock_unit() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, AutoProcessSellorders(), AddDevItemsToMarket(), AddOtherStuffToGammaMarket(), CreateWithRandomEID(), CreateBuyOrder(), CreateSellOrder(), FulfillSellOrderInstantly() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, GetOwnerRefundMultiplier(), GetNetworkNodeRange(), GetDebugInfo(), GetBandwithLoad(), OnDead(), IsVisible() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, IsTileChange(), IsNeighbouring2DInt(), IsInRangeOf3D(), Clamp(), Abs(), AddToZ(), GetHashCode() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, OnAction(), LoadAmmo(), ModuleState(), HandleException(), Finish(), ForceIdleState() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, SumRewardsFromTargets(), SubtractFetchItemsFromComponents(), SpawnTargets(), SnapPopNpcTargetsToPreviousStructures(), SendZoneAdvanceGroupOrder(), ScaleTargets(), select() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnDamageTaken(), OnBroadcastPacket(), OnBeforeRemovedFromZone(), NotImplementedException(), VisitModules(), UseItem(), UpdateVisibilityOf() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Perpetuum.Services.Sessions, OnReceived(), OnRsaKeyReceived(), SessionEventHandler(), SessionConnection(), Session() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, GetConnections(), foreach(), GetConnectionByObject(), MakeConnection(), IPBSConnectionHandler, IsAnyNodeOutsideOfNetworkRange() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetDateTime(), GetChars(), GetDataTypeName(), GetData(), GetFloat(), GetDecimal() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, AddLeaderboardReward(), AddActivityRate(), GetCurrentPoints(), GetClaimedTierIds(), GetActivityRates(), GetTiers(), InsertRedeemableItem() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, BuildSeasonAnnouncementParts(), AnnounceDailyPool(), AnnounceLeaderboard(), var(), SplitMessage(), Update() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateSlopeBitmap(), CreateStructuresMap(), CreatePlayersMap(), HandleRequest(), DrawMissionTargetLog(), DrawMissionTargetsOnGraphics(), switch() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, GenerateMyDictionary(), FilterWork(), Filter(), DeleteByStrucureEid(), InsertMissionTargetSpot(), InsertMissionTargetForStructure(), GetClone() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, PerpetuumException(), Perpetuum.Services.RiftSystem, OnUpdate(), AcceptVisitor(), SetDespawnTime(), SetConfig() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnEffectChanged(), OnDamageTaken(), LookingForHarvestingTargets(), LookingForMiningTargets(), OnTileChanged(), OnEnterZone(), OnRemovedFromZone() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, using(), TryNextRound(), GetLinesList(), GetFacilityInfo(), GetAdditiveComponentForTime(), OnRemoveFromGame(), Mill (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, ListCalibratedLines(), IsAtZero(), IsDeletable(), VALUES(), ToDictionary(), ToString(), SetRunningProductionId() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetCharacters(), GetItemShop(), GetDockingBaseDetails(), if(), GetPublicCorporationHangarStorage(), GetPublicContainerWithItems() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadToEnd(), ReadString(), ReadPosition(), AppendObject(), AppendPosition(), AppendPoint(), AppendArea() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, catch(), CheckIntrusionStartTimeAsync(), CleanUpIntrusionProductionStack(), ProcessStabilityChange(), ProductionStabilityGain(), ProductionStabilityLoss(), WriteNextIntrusionStartTimeToDb() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, MoveItemsToStorage(), LoadParentEntity(), LoadIsOnTrainingZone(), ProductionFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnLoadFromDb(), SetConnected() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnUpdate(), OnEnterZone(), OnOnlineStatusChanged(), OnConnectionDeleted(), WarmupEnergyState(), ToDictionary() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ScanUnitMissionTarget(), ResearchMissionTarget(), ScanMineralMissionTarget(), ScanContainerMissionTarget(), DrillMineralMissionTarget(), DockInMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, Update(), RemoveLock(), ResetLocks(), SetPrimaryLock(), ProcessRemovedLocks(), OnOwnerPropertyChanged() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetCountInfo(), GetAverageTimeInPast20Days(), GetAssignmentCount(), GetByContainer(), ManualDeliverTransportAssignment(), GetRunningTransportAssignmentWrapperEids(), GetTransportStorageEid() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, cast(), CreateMarketOrderFromRecord(), Delete(), GetByMarketEids(), GetByMarket(), GetExpiredOrders() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, GetBandwidthUsage(), FeedWithItems(), CheckAccessAndThrowIfFailed(), ForceDailyOffset(), if(), ICoreAcceptHandler (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleClientUpdate(), catch(), Disconnect(), HandleAuth(), PerpetuumException(), LogGenxyException(), OnStopped() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnInsertToDb(), OnDead(), OnDeviceCreated(), OnEnterZone(), UpdateVisibility(), AcceptVisitor(), ToDictionary() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Transfer(), CanStartVote(), CanDeleteVote(), CanSetVoteTopic(), GetVotes(), GetOrThrow(), GetVote() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, foreach(), dictionaryBuilder(), EnqueueMissionTargetAsync(), WasProgress(), switch(), StartAsync() (+19 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertByteArray(), ConvertArea(), return(), Serialize(), ConvertString(), ConvertStringArray(), ConvertPositionArray() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), TrashItems(), TraverseForStructureRootEid(), Perpetuum.Containers, OnDeleteFromDb(), OnSaveToDb(), SetItemName() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RemoveViewer(), UnRegisterCharacterFromDocument(), GetDocumentConfig(), GenerateResultFromDocuments(), GetAmountByType(), CheckOwnerAccess() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, Perpetuum.Services.Channels, LeaveAllChannels(), OnSessionAdded(), while(), Talk(), UnBan(), KickOrBan() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): Character.cs, SetExtensions(), RemoveAccountIdFromCache(), SetExtension(), GetPrivateCorporation(), GetExtensionsBonusSummary(), GetPlayerRobotFromZone(), LogTransaction() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, profiler(), Perpetuum.Zones, ProcessUpdatedUnits(), OnGangDisbanded(), OnGangCreate(), OnCharacterDeselected(), OnConnectionAccepted() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, ReturnReservedItems(), RemoveStorage(), return(), EndPrototype(), CreateWithRandomEID(), EndProduction() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, BulletinDescription, DeleteBulletin(), CreateBulletinDescriptionFromRecord(), CountEntries(), BulletinHandler, GetNewBulletinEntries() (+18 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetDefinitionAsPlantMineralFromPool(), SetDefinitionAsMineralFromPool(), SetDefinitionAsNpcFromPool(), SetDefinitionAsCPRGFromPool(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetSecondaryDefinitionFromMissionItemsPool(), TryCopyQuantityFromPrimaryLink() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, BuildSeasonScript(), Finish(), ApplyTimeText(), Back(), RemoveTierRow(), RemoveObjectiveRow(), RemoveLeaderboardRow() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): Entity.cs, LoadParentEntity(), GetFullTree(), IsCategory(), GetOrLoadParentEntity(), ClearChildren(), AddChild(), AddManyChild() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetWinnerCorporation(), GetPlayerTopScores(), GetPlayersWithScore(), GetWinnerCorporationEid(), OnUpdate(), IncrementScore(), IsHostileFor() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, NpcBossInfo(), HandleBossOutpostDeath(), HandleBossOutpostAggro(), GetNextSpawnTime(), if(), Equals() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, WriteLog(), TryWithdrawCredit(), ToString(), SendProductionEventToCorporationMembersOnCommitted(), SetPause(), PerpetuumException(), Perpetuum.Services.ProductionEngine (+17 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, FindNewAttackPositionAsync(), EjectCargo(), FindNewAttackPosition(), Enter(), IsLockValidTarget(), GetValidLocks() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, SaveGeneral(), SeasonDetailViewModel(), Activate(), AddObjective(), CanExport(), AddTier(), AddLeaderboardReward() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, GetBonusMultiplierForMissionStart(), FindMissionInProgressByMissionGuid(), FindMissionInProgressByMissionId(), for(), Initialize(), GetMissionInProgressCollector(), GetOrAddMissionBonus() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, FullMapScan(), Factory(), CorrectZone(), ProcessPlants(), PlantHandler(), PopulateZone() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfZero_long_throws_on_zero(), ThrowIfZero_double_rejects_values_within_epsilon_of_zero(), ThrowIfZero_int_passes_on_non_zero(), ThrowIfZero_int_throws_on_zero(), ThrowIfTrue_and_ThrowIfFalse_are_mirror_images(), ThrowIfNotNull_throws_when_the_value_is_present() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), ToDictionary(), SetOnlineStatus(), Perpetuum.Zones.PBS, SaveHelpersToDb(), SendNodeUpdate() (+16 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnFlocks(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, SetSpawnDelay(), GetAllMembers(), foreach() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, TryMakeFreeLockSlotFor(), SelectPrimaryTarget(), SetPrimaryDwellTime(), return(), ReturnToHomePosition(), Update(), UpdateHostile() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, LeaveChannel(), SetMemberRole(), Perpetuum.Services.Channels, PinnedAnnouncement(), CreateChannel(), Announcement() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, CastVote(), cast(), IVoteHandler, GetVotesByGroup(), InsertVote(), if() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, PlaceOneType(), IsAnySpotWithin(), MakeASnapshot(), IsKeepDistance(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, CleanUpOneSpot() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, TryGetLinkedTargetOrderForContainer(), SubmitItemToKiosk(), SignalParticipationByLocking(), TryGetLinkedTargetOrder(), InitMissions(), GetTargetsByProgressUpdate(), GetTargetsForMissionStructure() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateRelatedProperties(), UpdateAllProperties(), RobotComponent(), ToDictionary(), Update(), Initialize(), GetSlotFlagMask() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, Perpetuum.Modules.Weapons, if(), ModuleAction(), OnAction(), WeaponModule(), VisitUnitLock() (+15 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetAdditiveComponentForTimeWithLevelDifference(), GetAdditiveComponentForTime(), GetAdditiveComponent(), MoveItemsToStorage(), GetSlotExtensionBonus(), GetMaterialExtensionBonus() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnInsertToDb(), GetTargetUnits(), IsMyTarget(), OnEnterZone(), PBSEffectNode(), OnUpdate(), OnUpdateToDb() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, GetCorporation(), CollectHangarRentAsync(), CorporateHangar, Create(), Contains(), TryFindContainerRoot(), SetLogging() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, catch(), TryGetDockingBaseEidForMarketEid(), select(), GetPriceCollectorByMarket(), GetAllVisibleMarketsFor(), GetGlobalAverageHistory() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Update(), SetValue(), OnExpired(), Perpetuum.Zones.Terrains.Materials.Minerals, OnUpdated(), for() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, AreaUpdateInfo(), AddUpdateInfo(), switch(), OnTileUpdated(), Perpetuum.Zones.Terrains, SubscribeLayerUpdatedEvents() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, ProductionProcessor(), PerpetuumException(), LoadProductionsInProgress(), ProcessProductionsAsync(), RemoveFromRunningProductions(), InitProductionDescriptions(), GetFacility() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, WriteAllLines(), while(), WriteAllBytes(), WriteAllBytesAndMD5(), AppendAllLines(), FileSystem() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplySelfTeleportEnablerEffect(), ApplyHighwayEffect(), ApplyEffect(), ApplyPvPEffect(), SaveCombatLog(), RemoveInvulnerableEffect(), ResurrectAndLoseCargo() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, LockChangedHandler(), InitAmmo(), InitState(), Initialize(), Update(), switch(), Unequip() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, AddInsurance(), select(), Perpetuum.Services.Insurance, LoadInsurancePrices(), RemoveAll(), GetConditions(), GetCorporationInsurances() (+14 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, CheckSuccessAndFailMissions(), ChechBranchingMissionTargets(), GetAmountPerCycleByMineralDefinition(), for(), CollectRandomMissionsByLocation(), foreach(), InitGeoscanDocuments() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetLockedEpByAccount(), GetActiveCharactersCount(), GetEPData(), GetEpForActivityHistory(), InsertPenaltyPoint(), GetWallet() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddEquipmentSetThresholdsAsync(), AddActivityRatesAsync(), AddEquipmentSetMembersAsync(), AddEquipmentSetsMergeAsync(), foreach(), CollectPackageItemDefsAsync() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_pop_npc() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetItemWorkRangeOrDefault(), GetCoreConsumption(), GetCycleTimeMs(), GetCoreTransferred(), IsPlaceableOutsideOfDockingbaseRange(), GetTransferEfficiency(), IsCoreFull() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EconomyMoneySupplyRepository(), CommitAsync(), EconomyMarketHealthRepository(), EconomyInsuranceRepository(), PackageRepository(), MainViewModel(), OpenSettings() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetMaterialTypeAtPosition(), ForEachAreaInclusive(), GetAvailablePlantTypes(), GetAvailableMineralTypes(), DamageToPlant(), areaAction(), CountPlantsInArea() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, RemoveFromZone(), using(), TakeOver(), AddToDictionary(), ModifyConstructionLevel(), IsConstructionUp(), lock() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, if(), MissionAdministrator(), MissionExpireCycle(), LoadMissionBonuses(), UpdateExpiredMissions(), SetMissionBonus(), UpdateExpiredBonus() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, GetCycleTimeMs(), CreateActiveEnergyState(), Exit(), CreateWarmUpEnergyState(), VisitWarmUpState(), Update(), VisitEnergyState() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): Item.cs, Perpetuum.Items, Initialize(), OnPropertyChanged(), Item, ComputeHeight(), CreateWithRandomEid(), GetOrThrow() (+13 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, UpdateMissionStructure(), using(), catch(), ArgumentOutOfRangeException(), Perpetuum.Services.MissionEngine, MissionHelper, PlaceRandomPoint() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Update(), ReturnToHomePosition(), ToAttackCombatDroneAI(), return() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToDictionary(), SendDeliveryMessage(), SendCommandWithTransportAssignmentsAndContainer(), TakeCollateral(), ToString(), UpdateToDb(), PerpetuumException() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, AddLock(), IsInLockingRange(), Perpetuum.Robots, ResetLocks(), IsLocked(), SubscribeLockEvents() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, OnRemovedFromZone(), ModifyConstructionLevel(), OnEnterZone(), OnDead(), TryCollectCoreConsumption(), CreateActiveEnergyState(), AcceptVisitor() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, CreateNotificationMessage(), CheckRoleAndThrowIfFailed(), CheckPasswordAndThrowIfMismatch(), RemoveMember(), foreach(), Perpetuum.Services.Channels, IsOnline() (+12 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, BandwidthHandler(), AddDebugInfoToDictionary(), GetRemoteChannelByUnit(), GetRemoteChannelByEid(), GetRemoteChannel(), foreach() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, while(), SendToClient(), SendToCharacters(), SendToCharacter(), SendToAll(), lock() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckPlayerState(), CheckFieldTerminalRange(), CheckContainerType(), CheckContainer(), using(), OnCompleted() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, foreach(), ConsumeAmmo(), CreateBeam(), DoHarvesting(), CalculateEp(), AcceptVisitor() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, GetDebugInfo(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), GetConnectedHighwayTargets(), Perpetuum.Zones.PBS.HighwayNode, OnOnlineStatusChanged(), OnUpdate() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, GetGangData(), CompareGang(), Factory(), Gang(), CanSetRole(), ToDictionary() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, OnEnterZone(), lock(), Build(), AddLoot(), if() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): Mission.cs, Init(), GetPossibleSuccessorMissionIds(), GetMissionAverageSeconds(), GetTypeRelatedExtensionBonus(), CheckRequiredStandingsToOtherAlliances(), CheckPeriodicMissions(), AcceptVisitor() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, action(), CheckKillDistance(), DamageWallOnTile(), CorrectOnly(), Commit(), CubeAction(), GetPlantInfo() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, UnixTimeStampToDateTime(), if(), GetSteamIdAsString(), HasSteamApp(), GetSteamId(), SteamManager() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Repair(), Pack(), PackMany(), Perpetuum.Items, using(), Unpack() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CheckBuyOrderCounts(), CashIn(), CashInMarketFee(), LoadDefaultMarketsToDictionary(), Init(), if() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, InsertPBSLog(), GetCapsuleDefinitionByPBSObjectDefinition(), if(), HandleDockingBaseDead(), CollectConditions(), CheckZoneForDeployment(), DropLootToZoneFromBaseItems() (+11 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): Npc.cs, OnEnterZone(), IsHostileFor(), HandleNpcDeadAsync(), OnDead(), AcceptVisitor(), UpdateVisibility(), ShouldFlee() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, return(), MissionBonus(), Init(), Perpetuum.Services.MissionEngine.MissionBonusObjects, ToString(), SendUpdateToClient() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, if(), ApplyDespawn(), DoDespawnAction(), using(), UpdatePlayerState(), OnPlayerEnterZone() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, BaseAI(), ToGatheringIndustrialDroneAI(), ToHomeAI(), WriteLog(), Update(), ToEscortIndustrialDroneAI() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, PlantInfo, IsPlantOnMaximumState(), Perpetuum.Zones.Terrains.Materials.Plants, IsWallInLastFewStates(), Clear(), Check() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), ToInt(), ToFixedFloat(), ToByte(), ToBool(), while(), RotateRight() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, NewRobotDialog(), InitializeComponent(), Close(), Perpetuum.AdminTool.Views, PickAttributeChassis_Click(), OnPreviewKeyDown(), PickAttributeHead_Click() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), CreateDirectory(), AppendAllText(), ReadAllBytes(), ReadAllLines(), Perpetuum.IO (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, SeedTranslations(), SaveAsync(), OnCloneSourceChanged(), OnCloneChassisChanged(), OnCloneHeadChanged(), OnCloneLegChanged() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeDecrease(), OnNodeExpired(), OnNodeUpdated(), LoadMineralNodes(), MineralNode(), MineralLayer() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, Perpetuum.AdminTool.Export, VarName(), while(), foreach(), AddTechTreeAsync(), AddTechTreeNodePricesAsync() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Add(), Update(), IsEmpty(), GetByDefinition(), ILootItemRepository (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, GetWinnerCorporation(), Build(), AddParticipants(), Builder(), AddParticipant(), StabilityAffectingEvent (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IsInSameGang(), GetAttachedDisplayOrderForNpc(), GetAttachedDisplayOrderForContainer(), IsEveryNTurn(), SendReportToMissionEngine(), SpawnNpcOnSuccess(), CanHandleMissionEvent() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Perpetuum, extraInfoBuilder(), Factory(), FromRequest(), Build(), ToClient(), ToAccount() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), WriteNPCStateAnnouncerLog(), Strip(), IsUpdatable(), SapStateAnnouncer(), Perpetuum.Services.EventServices.EventProcessors (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, InterzoneGroup(), IsSpawned(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, UpdatePresence(), SpawnRandom() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, if(), Create(), HasEffectOrPending(), DespawnStrategy(), Update(), UnitDespawnerCanApplyEffect() (+10 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CloseAllChannels(), AcceptVisitor(), AddProperty(), RemoteControllerModule(), OnAction(), InitBandwidthHandler() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, ITerraformingOperation, CheckOneTileForSlope(), for(), GetSlopeFromBuffer(), TryDoOperationAndCheckAffectedBySlope(), ProduceDirection(), TerraformingOperationVisitor (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), PayOutToSeller(), SeasonActivityEvent(), return(), RecordWeeklyRawMatPurchase(), Market(), InsertVendorSellOrder() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, if(), GetNeighbors(), HasPath(), foreach(), CompareTo(), AStarFinder() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleEPBoost(), HandleCalibrationTemplateItem(), HandleServerWideEpBooster(), HandleRequest(), HandleLottery(), HandlePaint() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, if(), Enter(), GetCoreDemand(), GetKickStartCoreRatio(), ToWarmUpState(), OnWarmUpCycle(), ToActiveState() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetAdditiveComponent(), catch(), foreach(), return(), Repair, QueryPrices() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): Container.cs, Save(), RemoveItemOrThrow(), return(), RemoveItem(), RelocateItem(), GetItems(), if() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadByOwner(), IEntityRepository, Load(), Insert(), Delete(), LoadTree() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ScoreCandidate(), IsValidSupportPosition(), RunModules(), Perpetuum.Zones.NpcSystem.AI, for(), Exit(), FindSupportPosition() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, PublicAPIAttribute(), NotifyPropertyChangedInvocatorAttribute(), Perpetuum, PathReferenceAttribute(), HtmlElementAttributesAttribute(), ContractAnnotationAttribute() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), Get(), CreateLootItemFromRecord(), DeleteAll(), Delete() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), CheckReprocessCondition(), DeleteAllComponentsFromSql(), DeleteComponentFromSql(), ProductionLogList(), Perpetuum.Services.ProductionEngine, ProductionLogInsert() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, MissionRewardCalculator(), foreach(), Init(), if(), VisitMission(), MissionStandingChangeCalculator() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TranslatedName(), RemoveRow(), TryAddNew(), OpenNewRobotDialogAsync(), OnSelectedRowChanged(), OnSelectedCategoryNodeChanged(), OpenNewItemDialogAsync() (+9 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Stop(), RollNextSpawnTime(), RefreshBeam(), Perpetuum.Services.Relics.RelicManagers, Start(), DoGetRelicListDictionary() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, CheckEnablerEffect(), catch(), DoExtractMinerals(), CreateBeam(), using(), OnGathererMaterial() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetHealth(), SetRepackaged(), SetQuantity(), LootItemBuilder(), LootItem() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, FromRecord(), CountSelectableByType(), CountSelectableSpots(), CreateFromSpot(), SetSelectableSpotAmount(), Save(), Perpetuum.Services.MissionEngine (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartFromFieldTerminal(), MissionProcessor(), NpcPresenceExpired(), if(), catch() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CheckState(), CheckReinforcements(), CheckMessage(), if(), GetHomePos(), GetActiveReinforcments() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): Flock.cs, switch(), SpawnAllMembers(), SpawnOriginSelector(), RemoveAllMembersFromZone(), foreach(), for(), FlockFactory() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Factory(), GetMarket(), GetValidModifyInfo(), GetBaseEid(), ToDictionary(), ToString() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, GetIntrusionLootInfos(), CreateNpcLootInfoFromRecord(), foreach(), GetFlockLootInfos(), LootGeneratorItemInfo(), LootService (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, using(), Perpetuum.Zones.RemoteControl, Save(), SetTurretType(), OnUnitLockStateChanged(), IsHostile() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Update(), WriteLog(), CleanUpState(), PBSEffectSupplier, OnConnectionDeleted(), OnUpdate() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ClearFlocks(), Perpetuum.Zones.NpcSystem.Presences, OnFlockAllMembersDead(), OnFlockRemoved(), OnUpdate(), OnPresenceExpired() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), if(), foreach(), GenerateNewFlagsMap(), DrawStringTopLeft(), for(), DrawPassableInGreen() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionStructureTarget(), GenerateFakeInfoUseMissionLocation(), Init(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_pop_npc() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout(), RemoveFromZone(), Update(), ReferenceEquals(), PlayerTimeout(), PopulateNewSessionlessPlayers() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), if(), for(), FastRandom(), Perpetuum, NextLong() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, SetRandomName(), SetAllowDelete(), SetItemName(), PerpetuumException(), IsDeleteAllowed(), Perpetuum.Containers (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ForEachInCube(), DamageWall(), CleanPlantOnTile(), for(), RenewMaterial(), if(), KillOnDistance() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), SetRegistration(), UpdateValidUntil(), UpdateOwnerToSql(), GetRegisteredMembers(), Delete(), CreateNewToSql() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), Extract(), OnAction(), GenerateHeat(), UpdateProperty(), using(), switch() (+8 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateLeaderboardReward(), BuildInsertObjective(), BuildInsertTier(), BuildUpdate(), BuildInsert(), BuildDeactivate(), BuildDeleteObjective() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, MakeRelic(), IsValidPos(), RollNextSpawnTime(), Perpetuum.Services.Relics, catch(), IsSpawnTooClose(), GetRelicCount() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), foreach(), ApplyFieldEffect(), ApplyEffect(), CheckDeploymentAndThrow() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, UpdateProperty(), CalculateValue(), AddProperty(), BlobEmissionProperty(), BlobEmissionModulatorModule(), BlobEmissionRadiusProperty() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, ActivateSpark(), switch(), UnlockedSpark(), SendSparksList(), PerpetuumException(), GetUnlockedSparkData(), IsSparkUnlocked() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WritePosition(), WriteFloatBytes(), WriteLong(), WriteInteger(), WriteArray(), Perpetuum.GenXY, ToString() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), IsAlive(), GetPosition(), Init(), GetRelicInfo(), Perpetuum.Services.Relics, isLifeSpanExpired() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, CanExport(), ExportTemplateAsync(), OnFilterTextChanged(), MatchesFilter(), Discard(), ValidateGenxy(), TryAddNew() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadDefinitionConfigs(), GetByEid(), Init(), LoadAll(), GetEnablerAndRequiredExtensions(), TryGet() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), while(), SetMany(), Set(), LayerTypeFlags(), Perpetuum.Zones.Terrains (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadObjectivesAsync(), LoadTierDistributionAsync(), LoadParticipantCountAsync(), LoadObjectiveCompletionAsync(), LoadLeaderboardRewardsAsync(), LoadAllSeasonsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), Strip(), UpdateState(), GetNpcDef(), BuildTopicFromState(), foreach(), for() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, SuggestNextPresenceId(), SaveAll(), TryAddNew(), ResolveEntityName(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RemoveSelected() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, UpdateDefaultUnit(), ZoneUnitServiceFactory(), if(), GetAll(), AddUnit() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): Gate.cs, OnDamageTaken(), GetDebugInfo(), GetUnitsWithinRange2D(), IsVisible(), IsHostileFor(), ToDictionary(), UseItem() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Perpetuum.Services.ProductionEngine, GetFacilityAndCheckDocking(), if(), PBSFacilityConnected(), return(), ProductionManager() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, GetNextWave(), foreach(), GetHomePos(), GetActiveReinforcments(), CleanupAllAttackers(), CheckMessage() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, Update(), WeatherInfo(), WeatherService(), GetNextWeather(), GetCurrentWeather(), for() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, LoadTerminalPositions(), if(), Init(), InsertChunk(), Perpetuum.Services.MissionEngine, RunTestParallel() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), EntityRepository(), if(), while(), Perpetuum.AdminTool.Entities, GetFirstLevelChildren_() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, if(), Clamp(), GetLines(), AllowExtras(), IsNickAllowedForPlayers(), IsEmail() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, while(), ZoneTerraformTest, Perpetuum.RequestHandlers.Zone, HandleRequest_real(), lock(), HandleRequest(), foreach() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RandomPresence(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSpawner(), OnUpdate(), OnFlockAllMembersDead(), SpawnRandomFlock() (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, Get(), DeleteAllSparkTeleports(), DeleteAndInform(), foreach(), GetMaxSparkTeleportCount(), GetCostFromDescriptions() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, OnUpdate(), OnEnterZone(), MobileTeleport(), if(), CheckDeploymentAndThrow(), ApplyEffect() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, An_unparseable_string_reports_nothing(), A_reported_keyword_can_be_found_in_the_original_string(), Absent_or_blank_input_reports_nothing(), A_string_the_driver_accepts_reports_nothing(), The_driver_really_does_reject_the_installer_string(), The_keyword_the_installer_writes_is_reported() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetOwnerToSource(), WithCorePerTick(), SetType(), SetSource(), Factory(), EnableModifiers(), WithTargetSelector() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ProcessNewEffects(), Perpetuum.Zones.Effects, GetEffectsByType(), ProcessExpiredEffects(), GetEffectByToken(), CanApplyEffect(), ContainsOrPending() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnReloadClick(), OnStructuredEditClick(), OnSaveClick(), OnDeleteClick(), if() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), ReloadAsync(), RecalculateNowAsync(), OnIsRecalculatingChanged(), QueueSave(), Perpetuum.AdminTool.ViewModels (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, CombatLogPacket(), AppendLong(), AppendTarget(), AppendByte(), AppendInt(), PutInt() (+7 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, GetHashCode(), FindPath(), OnProcessNode(), FindPathAsync(), OnPathFinderDebug(), ToString() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, switch(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, while(), KeepOutDist(), IsInRangeOfBaseOrTeleports(), GenerateNoise(), IsValid() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, ListGoodiePacks(), LoadRedeemableItemById(), GetNonRedeemedCampaignIds(), RedeemableItem(), Perpetuum.Services.Relay, GetMyRedeemableItems(), Activate() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, DeleteAll(), Factory(), CreateFromRecord(), DeleteById(), Get(), values() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetTrainingDockingBase(), LoadUnit(), LoadUnitOrThrow(), Perpetuum.Units.DockingBases, GetStationService(), foreach(), GetPublicCorporationHangarStorage() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), TryAddNew(), RobotTemplateRelationsViewModel(), RemoveSelected(), ResolveTemplateName(), ResolveEntityName(), OnSelectedRowChanged() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Create(), Perpetuum.Groups.Alliances, PrivateAlliance, return(), LoadCorporationsFromDb(), IsCorporationMember() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), ToDictionary(), TryGet(), GetByEid(), if(), GetOrThrow() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, while(), GetNeighbors(), AStarFinderReusable, foreach(), Backtrace(), for() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), GetFlocksForPresenceLevel(), IEscalatingPresenceFlockSelector, GetMaxLevelForPresence(), IEscalatingFlocksReader, foreach() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, if(), GetDockingBaseEid(), IsFreelancerCorporation(), GetFreelancerCorporation(), GetBySchool() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, GangManager(), CreateGang(), DisbandGang(), Finish(), ChangeLeader(), RemoveMember() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetTargetRange(), UseTimeout(), SetSourceRange(), SetActive(), SetDescription(), SetLandingSpot(), SelectTypeByZones() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Parameters_are_passed_through_by_name(), The_default_timeout_is_thirty_seconds(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Perpetuum.Tests.Unit, ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Execute_on_no_rows_returns_an_empty_list() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, if(), ConsumeAmmo(), BlurTerraformingOperation(), GetTerraformingOperation(), CreateBeam(), switch() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, Perpetuum.Services.Standing, StandingInfo(), StandingRepository, InsertStandingLog(), InsertOrUpdate(), foreach() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, SpawnFlock(), OnUpdate(), GetSummonerPlayer(), if(), Init(), foreach() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, CreateAndAddFlock(), ClearFlocks(), OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnPresenceExpired(), InitStateMachine() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): Area.cs, GetOffset(), ContainsInInnerCircle(), GetHashCode(), ForEachXY(), FromRectangle(), Perpetuum, Position() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorChanges(), Perpetuum.Zones.Decors, SetDecor(), SampleDecorEnvironment(), InsertDecorSql(), DeleteDecor() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, InitCollection(), foreach(), if(), GetEffects(), CanApplyEffect(), ZoneEffectHandler() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, RemoveCurrentEffect(), Init(), OnEffectRemoved(), OnEffectChanged(), OnApplyEffect(), WarmUpEnergyState(), SaveToDb() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonCreate(), SeasonAddLeaderboard(), SeasonAddTier(), SeasonAddRate(), SeasonAddObjective(), Perpetuum.Services.Channels.ChatCommands, var() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, OnSessionDisconnected(), Get(), foreach(), IsOnline(), OnConnectionAccepted(), Contains(), switch() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetLevel(), GetFaction(), GetEP(), GetID(), GetByNameFromDB(), CreateRelicInfoFromRecord() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnSaveClick(), OnDataContextChanged(), OnReloadClick(), OnRemoveSelectedClick(), OnLanguagesChanged(), OnVmPropertyChanged(), while() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, CreateRelicSpawnInfoFromRecord(), GetRelicInfo(), GetRate(), GetPosition(), GetAll(), RelicSpawnInfoRepository() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): Egg.cs, Validate(), EndProgressBar(), CheckSummoners(), AcceptVisitor(), Egg(), ClearSummoners(), StartProgressBar() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Update(), IsMember(), Insert(), Perpetuum.Services.Channels, if(), Delete() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SaveAll(), SuggestNextDefinition(), TryAddNew(), ResolveName(), MatchesFilter(), catch(), ReloadAsync() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, Perpetuum.AdminTool.ViewModels, ReloadAsync(), OnThresholdPropertyChanged(), RemoveMember(), OnSelectedSetChanged(), EquipmentSetsViewModel(), CreateSet() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Enter(), Exit(), FindCoverPosition(), Update(), ToAggressorAI(), ToHomeAI(), Point() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), VALUES(), while(), WITH(), for() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetPropertyModifier(), AddProperty(), GetExplosionRadius(), GetCleanDamages(), CalculateCleanDamages(), WeaponAmmo (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Insert(), GravelConfiguration(), if(), GravelRepository(), GravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, TryInitUpnp(), SteamManager(), Start(), TerrainFactory(), switch(), Perpetuum.Bootstrapper, GetContainer() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, ToDictionary(), TryGetStanding(), WriteStandingLog(), StandingInfo(), ReloadStandingForCharacter(), GetStandingsList(), Init() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, AcceptVisitor(), if(), GenerateName(), GetPublicContainer(), GetFieldTerminalInfo(), FieldTerminal() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, ModuleData, for(), CategoryFlagsMask(), RobotTemplateEditorViewModel(), OnLegDefinitionChanged(), ReadModules(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), if(), MiningProbeAccuracy(), Perpetuum.Zones.Scanning.Modules, OnAction(), ConsumeAmmo() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), SetTargetFromConfig(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToDictionary(), LookUpTargetFromConfig(), if() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), SendMessageToAll(), SwitchZoneDegrade(), using(), if(), foreach(), CheckZoneId() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Subscribe(), Unsubscribe(), Perpetuum.Reactive, OnNext(), if(), Observable (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): Position.cs, Point(), IsInRangeOf2D(), GetUlongHashCode(), IsWithinRangeOf2D(), if(), for(), Equals() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), FindWalkableArea(), DoAoeDamage(), CheckLinearPath(), DoAoeDamageAsync(), FindPassablePointInRadius(), UpdateCorporation() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, while(), if(), CheckFieldTerminalRange() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), Perpetuum.AdminTool.ViewModels, nameof(), NewItemDialogViewModel(), OnCloneSourceChanged(), LoadCloneAsync(), InitializeAsync() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, NullMineralNodeRepository, Perpetuum.Zones.Terrains.Materials.Minerals, using(), MineralNodeRepository(), Update(), DecompressNodeValues() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Stop(), Update(), Start(), while(), ProcessLayerActions(), if() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, return(), WriteMailToTargets(), WriteToOutbox(), Perpetuum.Services.Mail, OpenMail(), ListFolder() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetPassablePositionFromDb(), GetZ(), IsWalkable(), GetPosition(), if(), FixZ() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadMarketDataAsync(), LoadAgeBucketsAsync(), LoadBasketAsync(), if(), EconomyMarketHealthRepository(), while() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), ReceiveCallback(), Send(), OnProcessOutputRawData(), switch(), IsConnected() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Increase(), AddOverheatEffect(), if(), Decrease(), RemoveAllOverheatEffects(), lock() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, IsInRangeOf3D(), GenerateSpecimenProcessingItemList(), AppendTopScoresToPacket(), IncrementPlayerScore(), GetItemInfo(), AppendPlayerTopScoresToPacket(), SubmitItem() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, OnFilterTextChanged(), LoadAsync(), LoadSelectedDetailAsync(), DeletePackage(), NewPackage(), AddItem(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateGrid(), UpdateHolderCell(), Update(), TerrainUpdateNotifier(), foreach(), ForceUpdateGrids() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, CheckState(), CheckMessage(), catch(), HandleMessage(), foreach() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfTrue(), ThrowIfNotNull(), ThrowIfError(), ThrowIfFalse(), ThrowIfNullOrEmpty(), Equals() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadTree(), Update(), LoadRawTree(), Perpetuum.EntityFramework, LoadByOwner(), GetName(), GetFirstLevelChildrenByOwner() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RefreshAsync(), RemoveBasketItem(), QueueSaveBasketItem(), Perpetuum.AdminTool.ViewModels, EconomyMarketHealthViewModel(), if() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule(), SetupEffect(), Perpetuum.Modules.RemoteControl, OnStateChanged(), OnApplyingEffect(), foreach() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SpreadDecorDelete(), InsertDecorSql(), SpreadDecorChanges(), SampleDecorEnvironment(), Perpetuum.Zones.Decors, DrawDecorEnvironment() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, UpdateVisibility(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), OnUpdate(), OnUnitLockStateChanged(), IsHostileFor(), IsDetected() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Intersect(), Slice(), if(), SqrDistance(), Contains(), Distance() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, switch(), TrainingExitStrategy(), HardcodedLookUp(), DoTeleport(), Factory() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StateToDictionary(), StopShutDown(), StartShutdown(), Shutdown(), if(), SendStateToAll() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllianceEidByFractionString(), AllianceNameOrNickTaken(), AllianceRoleHistory(), foreach(), switch(), if() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsUniqueCategoryFlags(), IsCategoryExists(), IsCategory(), Perpetuum, return(), GetCategoryFlagsTree() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, IRelic, GetPosition(), GetRelicInfo(), Init(), SetLoots(), RemoveFromZone() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, IsAllianceDefault(), GetByAlliance(), GetPureCorporationFromAllianceByPostFix(), GetPureCorpsByAlliance(), GetMegaCorporationEids(), GetCorporationName(), GetAllianceEidByCorporationEid() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, RefreshNowAsync(), Perpetuum.AdminTool.AutoMarket, switch(), LoadPricingTraceAsync(), LoadGatherBreakdownAsync(), LoadDerivedMaterialsAsync(), LoadOrdersAsync() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Silence_is_reported_against_a_threshold(), Receiving_data_resets_the_silence(), Perpetuum.Tests.Unit, Silence_is_measured_from_the_last_received_data(), ConnectionActivityTests, A_new_connection_has_not_been_silent() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionFromTheListRunning(), AddMissionInProgress(), NofRunningMissions(), IsMissionCurrentlyRunning(), AnyMissionOfCategotryRunning(), MissionInProgressCollector (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, ArgumentOutOfRangeException(), CollectMissionSpots(), DisplayMissionSpotsProcess(), DoBeams(), Factory(), switch() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, FakeDbCommand(), Prepare(), RemoveAt(), Perpetuum.Tests.Fakes.Data, IndexOf(), Contains() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ProcessComponentRequirement(), GetPrototypeDefinition(), Factory(), Perpetuum.Services.ProductionEngine, GetRequiredComponentsInfo(), ToDictionary(), SpawnRequiredComponentsAdmin() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, return(), SmartCreature(), UpdatePseudoThreats(), RemovePseudoThreat(), RecalculateMaxCombatRange(), if(), foreach() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, SaveAll(), RemoveSelected(), ReloadAsync(), MatchesFilter(), catch(), Perpetuum.AdminTool.ViewModels, PresencesViewModel() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, Start(), SignIn(), SelectCharacter(), Perpetuum.Tests.Fakes.Sessions, SendMessage(), HandleLocalRequest() (+5 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, AddItem(), CorporateHangarFolder, AcceptVisitor(), SetLogging(), Perpetuum.Groups.Corporations, ReloadItems() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Perpetuum.Zones.Beams, Beam(), IBeamBuilder, Build(), WithType(), WithSource(), WithSlot() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, Perpetuum.AdminTool.Economy, LoadTop10CorpAsync(), LoadTop10Async(), LoadSnapshotsAsync(), LoadTotalNicAsync(), LoadAsync() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, GetServerInfo(), Deserialize(), Serialize(), PostCurrentServerInfoToWebService(), Perpetuum.Services.Relay, SaveServerInfoToDb() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), Send(), SendHandshake(), SendAsync(), Perpetuum.Network, OnReceived() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), DrawMissionTargetLog(), switch(), SendBitmapFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyFalloff(), ModifyCycleTime(), ModifyOptimalRange(), GetParentRobot(), if() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), StackFSM, OnStateChanged(), Perpetuum.StateMachines, Push(), Pop() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, OnUpdate(), Initialize(), Kill(), IsMedicineLeft(), OnEnterZone(), GetWallHealerRadius() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Stop(), Refresh(), Perpetuum.Services.Insurance, Start(), RefreshAsync(), if() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildUpsertThreshold(), BuildRenameSet(), RawSqlChange(), Perpetuum.AdminTool.EquipmentSets, BuildInsertSet() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, if(), foreach(), ReadAll(), IMineralConfigurationReader, Perpetuum.Zones.Terrains.Materials.Minerals, MineralConfiguration (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): Damage.cs, Damage(), Build(), CalculateDamages(), CalculatePlantDamages(), WithDamages(), WithAllDamageTypes(), Perpetuum.Modules.Weapons (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitLevelTerraformingOperation(), VisitSingleTileTerraformingOperation(), Update(), using(), VisitBlurTerraformingOperation(), FeedbackTypeSelector (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Contains(), Clear(), AddOrUpdateIndustrialTargetWithValue(), GetMostValuableTarget(), foreach(), if() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), RefineQuery(), GetMaterialMultiplier(), RealMaxSlotsPerCharacter(), Refine(), Perpetuum.Services.ProductionEngine.Facilities (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, switch(), ProductionInProgressRepository(), PauseProduction(), if(), ProductionInProgress(), ResumeProduction(), ToDictionary() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, using(), ListMails(), DeleteMail(), DeleteFolder(), SendWelcomeMailBeginTutorial(), OpenMail(), NewMailCount() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Perpetuum.Groups.Corporations, return(), GetMaximumProbeAmount(), GetProximityProbeEids(), GetOrThrow(), Create() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnRemoveClick(), OnReloadClick(), OnSaveClick(), OnShowFlocksClick() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), HandleRequest(), if(), UnstackAmount, CheckContainerType() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, NullZoneSession, CancelLogout(), EnqueueLayerUpdates(), Perpetuum.Zones, ResetLogoutTimer(), SendBeam() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), Perpetuum.Units, OnArmorChanged(), return(), SetFlag(), HasFlag() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, TakeSnapshotAsync(), Start(), Stop(), TakeSnapshot(), Perpetuum.Services.Economy, if() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, foreach(), CreateValidator(), ValidateSelectedPoints(), TargetSelectionValidator(), ITargetSelectionValidator, IsTargetSelectionValid() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, using(), GetConstructionRadius(), catch(), CheckDefinitionRelatedConditionsOrThrow(), Perpetuum.Zones.PBS, OnRemovedFromZone(), OnDead() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, ApplyEffect(), AcceptVisitor(), Update(), SetRenewRequired(), if(), OnApplyingEffect() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceCreated(), OnDeviceDead(), OnUnitsFound(), ReloadRegistration(), IsAllProbesVisible(), GetRegisteredCharacters() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), return(), Map(), InitRelayManager(), ReleaseAllUpnp(), InitGame(), if() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, ToString(), Perpetuum.Zones.NpcSystem.SapAttackers, if(), HasActivePresence(), NotImplementedException(), GetNextPresence() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToPropertyModifier(), Perpetuum.Items, ToDictionary(), ItemProperty(), ToDebugString(), foreach() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdatePlayerVisibility(), IsDetected(), IsInRangeOf3D(), IsVisible(), Perpetuum.Units, GetVisibility() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, IsHostileFor(), IsFriendly(), AcceptVisitor(), UpdateUnitVisibility(), OnAggression(), Perpetuum.Zones.RemoteControl, OnUpdate() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), IsExcluded(), ToString(), Perpetuum.Services.RiftSystem, IN(), GetPosition(), foreach() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, RemovePlayer(), ProcessQueue(), QueueItem, ProcessQueueAsync(), Perpetuum.Zones, foreach(), catch() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToAll(), SendToCharacters(), SendToCharacter(), SendToAccount(), Perpetuum (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, Perpetuum.EntityFramework, GetByName(), IEntityDefaultReader, GetDefinitionsByCategoryFlag(), GetByEid(), GetAll() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionIDsByName(), Extension(), GetExtensionByID(), GetExtensionByName(), GetExtensionIDByName(), GetRequiredExtensions(), GetExtensionPrerequireTree() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Build(), AddEntityInfo(), AddItemInfo(), Visit(), InfoBuilder(), HandleRequest() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToString(), OnFlockNpcCreated(), RemoveFlock(), LoadFlocks(), ToDictionary(), Perpetuum.Zones.NpcSystem.Presences, CreateFlock() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, Perpetuum.Groups.Gangs, GetGangByMember(), IGangManager, GetGang(), JoinMember(), DisbandGang() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), if(), HandleRequest(), RelocateItems, catch() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, DirectionTo(), FloodFill(), Distance(), return(), GetNonDiagonalNeighbours(), IsInRange(), Perpetuum (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, if(), HandleRequest(), CheckPvpState(), CheckFieldTerminalRange() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByRaceID(), FilterByMissionLevel(), GetStarterMaster(), GetRelatedTemplate(), GetRandomIndustrialNpc(), GetRelatedTemplateOrDefault() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SpawnNextWave(), IsValidSpawnPosition(), NextWaveReady(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, RunTask(), SetSpawnDelay() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionIssuer(), FromRecord(), CheckStanding(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionReward() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), ToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnEnterZone(), OnUpdate(), IsContributing(), GetLevelIncrease() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), catch(), AcceptVisitor(), Use(), Perpetuum.Services.MissionEngine.MissionStructures, IsInAlarmSwitchRange() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), AddToDictionary(), DockingBaseMapVisibility(), SetDockingBaseVisibleOnMap(), NetworkMapVisibility(), OnSave() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Perpetuum.Collections.Spatial, GetCellCoordIndex(), if(), Grid(), GetCells(), foreach() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MissionAgent(), GetConfigMissionsByCategoryAndLevel(), Init(), if() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendTerrainData(), ResetLogoutTimer(), SendPacket(), SendBeamIfVisible(), SendBeam(), Stop() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsUnitWithCategoryInRange(), GetUnitsWithinRange2D(), IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), GetUnits(), UpdateUnitRelations(), GetTeleportColumns() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), GetAsUnit(), DeleteFromDb(), Equals(), DebugDictionary(), ToDictionary(), GetDisplayType() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), PerpetuumException(), GetParentDockingBase(), if() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo, using(), if(), HandleRequest(), CheckCombatState() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), FindNextRoamingPosition(), CompareTo(), Distance(), CalculateCost(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), DataRecordStepper(), Contains(), default(), ToInsertString(), RecordsToDictionary(), Perpetuum.Data (+4 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Factory(), CombatLogger(), catch(), Expired(), Log(), Save() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), Clear(), GetOrAddHostile(), foreach() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, AcceptVisitor(), ConsumePlasma(), AddProperty(), OnError(), Perpetuum.Modules, NoxModule() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToAsync(), if(), CompositeProcess(), AsyncProcess(), TimedProcess() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, while(), InsertAndGetIdentity(), Update(), Perpetuum.Data, ToDictionary(), foreach() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), ConvertIntArray(), if(), foreach(), ConvertLong(), converter(), ConvertEnumerableStringObject() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, if(), ExecuteAsync(), catch(), while(), ServerStart(), StopServer() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, if(), BeamService(), foreach(), Clear(), Add(), Remove() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Remove(), RemoveEffects(), Update(), while(), if(), ContainsEffect(), foreach() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlob(), CalculateValue(), Update(), if(), Perpetuum.Zones.Blobs, ApplyBlobPenalty() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, if(), CombatAI(), BuildPath(), UpdatePrimaryTarget(), SetLockForHostile(), UpdateHostiles(), TryPriorityStrategy() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), Enter(), BeginSummonState(), AddSummoner(), Update(), if(), foreach() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): Module.cs, Perpetuum.Modules, BuildModuleInfoPacket(), ParentIsPlayer(), GetPropertyModifier(), GetPropertyModifiers(), ToDictionary(), Unequip() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, PerpetuumException(), while(), using(), return(), foreach(), catch(), CountNonDiagonalPlants() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, AddOwnerIncome(), Perpetuum.Zones.Intrusion, using(), GetMySitesLog(), DoSiegeCorporationSharePayOut(), DoSiegeCorporationSharePayOutAsync() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Perpetuum.Services.Channels, Update(), Insert(), GetAllByCharacter(), IChannelMemberRepository, HasMembers() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Start(), Stop(), Perpetuum.Threading.Process, foreach(), Update(), _updater() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Perpetuum.Groups.Gangs, UpdateMemberRole(), Update(), UpdateLeader(), GetGangIDByMember(), Delete(), GetAll() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, PostCoreSubtract(), Perpetuum.Zones.PBS.ArmorRepairers, ToDictionary(), TryCollectCoreConsumption(), OnEnterZone(), GetChargeAmount(), CreateActiveEnergyState() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ContainerLocator, FromRecord(), Insert(), GetIssuerCorporationByCategory(), Init(), DeleteFromDb(), switch() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), LogEventBase(), Perpetuum.Log, ToDictionary(), Perpetuum.Services.TechTree (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, if(), PerpetuumException(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), HarvestPlant(), switch() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetLevel(), TryGet(), SelectById(), Perpetuum.Services.ExtensionService, if(), GetEnumerator() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleErrorToPlayer(), SendModuleStateToPlayer(), ActiveModule(), IsInRange(), CreateBeam(), GetLineOfSight(), if() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, GetLiveHighwaySegments(), Factory(), BoundingArea(), Update(), IsPointWithinRange(), Start(), Perpetuum.Zones.PBS (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, CompareTo(), if(), Equals(), GetHashCode(), ToDictionary(), return() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnUpdate(), Log(), if(), OnFlockRemoved(), OnFlockAdded(), CreateAndAddFlock(), AddFlock() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawWorstSpotsMap(), foreach(), if(), GetColorBySpotType(), ArgumentOutOfRangeException() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), RemoveComponent(), UpdateCategory(), Perpetuum.AdminTool.NewItem, HasDuplicateIngredients(), AddComponent() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadAsync(), if(), LoadActivePlayerCountAsync(), EconomySinkRepository(), LoadRawmatLast30Async(), LoadInsuranceCoverageAsync() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests, while(), ProcedureNameFromDocumentedFileName(), Every_documented_function_exists(), DocumentedNames(), Every_documented_stored_procedure_exists() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TargetRandom(), TryInvokeStrategy(), TargetMostHatedOrClosest(), primaryLockSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetClosest() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetZoneConfig(), GetForZone(), CreateZoneRiftConfigFromRecord(), GetMaxRifts(), GetMaxLevel(), ZoneRiftConfigReader() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, if(), FindRelicPosition(), for(), MakeRelic(), GetNextRelicType(), RefreshBeam() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), Perpetuum.Services.Looting, SplittableLootGenerator(), LootGenerator(), Generate(), GetInfos() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Add(), Get(), Perpetuum.Units, OnPropertyChanged(), if(), GetUpdatedProperties() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToDictionary(), Perpetuum.Zones.Environments, SampleEnvironment(), Tile, Position(), ListEnvironmentDescriptions(), ToPosition() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, InsertOrUpdate(), GetStandingLogs(), GetStandingForCharacter(), GetAll(), DeleteNeutralStandings(), Perpetuum.Services.Standing (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, CreateRelicZoneConfigFromRecord(), RelicZoneConfig(), GetZoneConfig(), GetTimeSpan(), Perpetuum.Services.Relics, GetZoneRelicConfiguration() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ToAggressorAI(), if(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, GatheringIndustrialDroneAI(), UpdateIndustrialTarget() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Delete(), AccountRepository, Update(), return(), Perpetuum.Accounting, GetBySteamId(), GetAccessLevel() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsDetected(), HunterDrone(), IsInRangeOf3D(), GetVisibleUnits(), if(), UpdateUnitVisibility() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, if(), ComputeChanges(), ComputeDeleteChanges(), foreach(), BuildStatChanges(), RawSqlChange() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, Perpetuum.IO, ReadLayerAsByteArray(), if(), MoveLayerFile(), MD5(), CreateLayerPath() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLoggerFactory(), if(), IChannelLogger, ChannelLogger(), MemberLeft(), MemberJoin() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, DropLootFromSecondaryDefinitionToZone(), foreach(), AttachToUnit(), ToString(), ZoneMissionTarget(), OnHandleMissionEvent(), ToDictionary() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, WriteStandingLog(), GetReputationFor(), SetStanding(), IStandingHandler, Perpetuum.Services.Standing, ReloadStandingForCharacter() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDistance(), ShouldStopFleeing(), Enter(), ToHomeAI(), Update() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), ToString(), TryGetMinSlope(), TryGetMaxHomeRange(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), foreach() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, LogTransaction(), PrivateCorporation(), PerpetuumException(), return(), CanTransfer(), CancelAllCorporationOrders(), CanPayOut() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, InitializeComponent(), catch(), if(), ConnectionSettingsWindow(), OnTestClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, ClearRole(), CleanUpHangarAccess(), CleanUpCharacterPBSRoles(), Perpetuum.Groups.Corporations, HasRole(), IsAnyRole(), HasAllRoles() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, while(), IsNeighbouring(), Perpetuum.Collections.Spatial, GetNeighbours(), ToArea(), ToString(), GetHashCode() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, Update(), RunTask(), switch(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, if(), foreach() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, return(), LoadAccount(), An_ordinary_login_reports_no_ghost_at_all(), Perpetuum.Tests.Unit, private(), A_stale_login_still_holding_its_session_is_reported_with_its_silence() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnRemovedFromZone(), ToDictionary(), TeleportColumn(), Perpetuum.Zones.Teleporting, if(), GetTeleportDescriptions() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemsFromDictionary(), CreateFromDictionary(), ItemScoreSum(), BuildComponents(), Perpetuum.Items.Templates, OnBuild(), RobotTemplateFactory() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Perpetuum.Threading.Process, IProcessManager, RemoveFirstProcess(), RemoveProcess(), foreach() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, CheckFacilitySlots(), GetPricePerSecond(), GetDockingBase(), foreach(), GetStorage(), if(), OnRemoveFromGame() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnDiscardClick(), InitializeComponent(), FindParentEntitiesVm(), OnDeleteEntityClick(), OnAddStatClick(), Perpetuum.AdminTool.Views, while() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): SAP.cs, using(), SendSAPPlayerInfoPacketToPlayer(), SAPPlayerInfo(), OnRemove(), foreach(), ExtendTimerOnce(), if() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToString(), ToDictionary(), return(), if(), FromDbDataRecord(), Extension() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), Perpetuum.Items, NormalizeExtensionBonus(), ResetToDefaultValue(), Multiply(), AppendToPacket(), Add() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, BuildScanResultPacket(), ScanItems(), foreach(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), if() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnRemoveClick(), if(), InitializeComponent(), OnReloadClick(), OnAddClick(), OnSaveClick() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, When(), WhenNonQuery(), RowsAffectedFor(), lock(), foreach(), if() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, BuildInsertPackageWithItems(), BuildUpdatePackage(), foreach(), BuildInsertPackageItem(), BuildDeletePackageItem() (+3 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CorporationFittingPresetRepository(), CharacterFittingPresetRepository(), if(), Perpetuum.RequestHandlers.FittingPreset, Sender(), HandleRequest() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), Update(), Log(), Stop(), Start(), Perpetuum.Services.EventServices, OnMessageReceived() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToString(), GetAll(), ToDictionary(), IZoneConfigurationReader, GetStorage(), Perpetuum.Zones (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Beam(), if(), NewBuilder(), Perpetuum.Zones.Beams, Dispose(), BeamExpiredCallback() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, ShieldGeneratorModule(), UpdateProperty(), SetupEffect(), switch(), Perpetuum.Modules.EffectModules, if() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), GetAll(), DeleteByID(), Get(), Delete(), Update() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), ToDictionary(), CreateFromDataRecord(), GetHashCode(), Perpetuum.Services.TechTree, Extension(), GetEnablerExtension() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, foreach(), if(), AreaBomb, AcceptVisitor(), IsHostileFor(), Perpetuum.Zones.Eggs (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonObjective, SeasonActivityRate, SeasonCharacterPoints, SeasonLeaderboardReward, Perpetuum.Services.Seasons, Season (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, foreach(), for(), Clear(), SetRadiusOnTeleports(), if(), ZoneCreateTerraformLimit (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, Flush(), Factory(), if(), FileLogger(), foreach() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), BaseInfoToDictionary(), Entity(), foreach(), if(), OnCompletedTransaction(), OnSaveToDb() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), if(), Ice(), PerpetuumException() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, foreach(), EnqueueMove(), Create(), Start(), ProcessQueue(), StopAndDispose(), Perpetuum.Players (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Update(), Start(), FakeRequest(), EnqueueAccount(), SendStateToClient(), ConfigOnlyAllowAdmins() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), RemoteSensorBoosterModule(), CanApplyEffect(), OnError(), OnApplyingEffect(), if() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, Perpetuum.Modules, UnequipAmmoToContainer(), VisitAmmo(), GetAmmo(), CheckLoadableAmmo(), AddChild(), ConsumeAmmo() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): Item.cs, CanStackTo(), AddPropertiesToDictionary(), GetBasePropertyModifier(), StackTo(), UpdateAllProperties(), if(), Unstack() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, TcpConnection(), while(), Receive(), OnProcessReceivedRawData(), if(), catch(), OnHandleSocketException() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Profiler, ExecutionTimeOf(), for(), CreateUpdateProfiler(), Perpetuum, if() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), RobotHelper(), LoadRobot(), Perpetuum.Robots, if(), GetRobot() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, CorporationEffect, if(), OnTick(), OnRemoved(), GetTargets(), Perpetuum.Zones.Effects (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, CommandText(), DbConnectionFactory(), ExecuteNonQuery(), return(), SetParameters(), Timeout(), using() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, MissionBonusCollector, ActiveBonuses(), foreach(), AddBonus(), GetBonusWithConditions(), RemoveBonus() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, if(), GetNodes(), GetItems(), for(), Remove(), Perpetuum.Collections.Spatial (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), ObjectiveFilterOption(), catch(), BuildMaterialLists(), foreach(), if(), IsCategoryMatch() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, if(), AppendInt(), AppendGuid(), BinaryStream(), AppendLong(), for(), AppendByte() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, foreach(), AcceptVisitor(), AddProperty(), UnitVisibility(), OnAction(), GetDamageBuilder(), Perpetuum.Modules (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Perpetuum.Tests.Fakes.Data, Dispose(), ChangeDatabase(), CreateCommand(), Close(), BeginTransaction() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, GetResultingDefinitionFromCalibrationDefinition(), GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram(), GetProductionPriceModifier(), GetProductionDuration() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, GetExpiredVolunteers(), SendVolunteerStatusToMembers(), IVolunteerCEOService, GetVolunteer(), TakeOverCeoRole(), Perpetuum.Groups.Corporations (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Decrypt(), Crypt(), Perpetuum, lock(), Rc4InitializeByte(), for() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, GetBalance(), Perpetuum.Accounting, OnCommited(), OnBalanceUpdating(), if(), PerpetuumException() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, BackgroundProcess(), using(), foreach(), Perpetuum.RequestHandlers.Markets, if(), MarketModifyOrder() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddLanguage(), UnusedLanguages(), while(), TryAddKey(), Load(), Save(), RemoveRow() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), EnergyStateFactory(), ActiveCoreState(), if(), IsHostile(), Enter(), WarmUpCoreState() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, RemoveFlock(), OnSpawned(), OnFlockAdded(), OnFlockAllMembersDead(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnUpdate(), foreach() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, if(), while(), Perpetuum.AdminTool.Templates, ToInt(), ToIntArray(), RobotTemplateEditorRepository() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, OnEnterZone(), foreach(), IsDeconstructAllowed(), Kill(), AuthorizedCorpOfficers() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), GetArtifactInfo(), GetArtifacts(), GetArtifactLoots(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, ZoneTicket(), if(), using(), TryDecrypt(), Encrypt() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, foreach(), StrongholdPlayerStateManager(), if(), WeatherEventListener(), Perpetuum.Bootstrapper.Modules, Load() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, if(), DequeueTerraformingOperations(), AffectedTile(), foreach(), EnqueueTerraformingOperation(), SendAffectedPositions(), TerraformHandler() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), LoadFromClone(), HasDuplicateConfigColumns(), foreach(), if(), AddConfigRow() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, SpawnRelic(), using(), if(), while(), RefreshBeam(), UpdateRelics(), foreach() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), if(), IsSet(), foreach(), Perpetuum.AdminTool.Entities, AttributeFlagsCatalog() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, IsHostileFor(), catch(), foreach(), using(), OnUpdate(), Perpetuum.Zones.RemoteControl, SetTurretType() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), in(), CreateTeleportDescriptionFromRecord(), GetAll(), if(), Perpetuum.Zones.Teleporting (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, SubtractFromWallet(), CharacterWalletHelper(), if(), GetWallet(), Perpetuum.Accounting.Characters, AddToWallet() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), GetDefaultValue(), GetFormula(), Perpetuum, if(), IsPublic() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, using(), HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, if(), CalculateTime(), BuildIntrusionPacket(), foreach(), BuildReinforcePacket(), GetRandomModifier() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): Flock.cs, LootGenerator(), if(), Log(), Flock(), CreateMemberInZone(), AddMember(), OnNpcCreated() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName(), HandleRequest(), using(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnCommitClick(), MainWindow(), OnLogoutClick(), OnOpenSettingsClick() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, Factory(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), Build(), if() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, ZoneExtensions, DrawEnvironmentByUnit(), DrawEnvironmentByDefinitionAndPosition(), DrawBlockingByDefinition(), Perpetuum.Zones, DrawEnvironmentForDecor(), CleanBlockingByDefinition() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, if(), CleanUp(), foreach(), catch(), MarketCleanUpService(), Perpetuum.Services.MarketEngine (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), HandleRequest(), UnpackItems, Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, LoadAll(), ToDictionary(), ZoneSectorList() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, GetDebugInfo(), ExtractWithinRange(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction(), SetOnlineStatus(), OnUpdateToDb(), ToDictionary() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities, ApplySnapshot(), CreateNew(), OnIsQueuedChanged(), EntityDefaultSnapshot (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, Perpetuum.Zones.RemoteControl, IsHostilePlayer(), OnBeforeRemovedFromZone(), OnUpdate(), RemoveFromZone(), SetBandwidthUsage(), SetCommandRobot() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, EntitiesView(), Perpetuum.AdminTool.Views, OnNewEntityClick(), OnApplyCategoryClick(), OnShowAllCategoriesClick(), OnCategoryTreeSelectedItemChanged(), OnReloadClick() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest, PerpetuumException(), using(), Perpetuum.RequestHandlers.Socials, switch(), if() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), Perpetuum.Zones.Terrains, SetValue(), GetValue(), if(), GetArea(), CopyAreaToByteArray() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, Perpetuum.Services.ProductionEngine.Facilities, GetTimeExtensionBonus(), GetSlotExtensionBonus(), InsuranceQuery(), GetFeeExtensionBonus(), GetInsuranceDays(), catch() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetAllByCharacter(), Delete(), GetAll(), GetAllByDockingBase(), Get(), Perpetuum.Services.Sparks.Teleports, Insert() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, if(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, Update(), GetAll(), foreach() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Init(), CreateFromProgressUpdate(), CreateFromRecord(), foreach(), GetRunningMissionsSql(), SetCurrentTargetOrder(), ToString() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnAddThresholdClick(), if(), OnAddMemberClick(), InitializeComponent(), EquipmentSetsView(), Perpetuum.AdminTool.Views (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, OnIsQueuedChanged(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), RobotTemplateRow() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, foreach(), ExtensionPickItem(), AddRow(), Initialize(), RemoveRow(), LoadFromClone() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickAttributeMain_Click(), InitializeComponent(), Close(), Perpetuum.AdminTool.Views, NewItemDialog() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests, Duration_above_fourteen_days_is_rejected(), Five_plus_five_activations_stack_to_plus_twenty_five_for_one_hundred_twenty_hours(), Expired_state_is_not_reactivated_or_extended(), Bonus_above_twenty_five_is_rejected(), Activation_adds_duration_to_remaining_time() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), ProductionLine(), return(), LoadByProductionId(), if(), CalculateDecalibrationPenalty(), CreateFromRecord() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, if(), Dispose(), ReadLock(), WriteLock(), TimeoutException(), Write() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, RemoveUnit(), SetGang(), IZone, Enter(), AddUnit(), GetUnit() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackReward(), WriteLog(), ReturnToLocalPublicContainer(), TransportAssignment(), PaybackCollateral(), if(), GetLocalPublicContainer() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, catch(), TradeAccept(), if(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), PutPlantOrThrow(), IsWallConditionsMatch(), PlantSeedDeployer(), IsPositionValidForPlantingOrThrow(), for(), if() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, FindSpawnPosition(), CheckState(), ExpireWave(), CheckReinforcements(), CheckMessage(), GetNextWave(), OnSpawning() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForFetch(), if(), GenerateFakeInfoWithSearchOriginAndRandom(), foreach() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Position(), ToPosition(), SqrDistance(), Vector2(), Point(), GetNeighbours(), foreach() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), Perpetuum.Data, using(), Query(), CreateTransactionAsync(), CreateTransaction() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), GetFinishedPeriodicMissions(), FinishedMissionsClearCache(), GetFinishedAndLastMissions(), GetSuccessfullyFinishedMissions(), if() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), CheckCpuForModule(), InitProperties(), Perpetuum.Robots, CheckPowerGridForModule(), GetPropertyModifier(), CamouflageBonus() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnOnlineStatusChanged(), OnOrphanedStateChanged(), SendNodeUpdate(), SendAttackAlert(), OnConstructionLevelChanged(), ForceDeconstruct() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, if(), GetSpreadingBasedWinnerPlantType(), foreach(), for(), GetPlantInfoForClient() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, Initialize(), foreach(), AddAggModRow() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Perpetuum, Get(), GetAll(), IReadOnlyRepository, Insert(), IRepository (+2 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, action(), if(), IntervalTimer(), Perpetuum.Timers, Update(), Reset() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialHandler(), RareMaterialInfo(), CreateFromDbDataRecord(), if(), GenerateRareMaterials(), foreach() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSPrototyperEnablerNode, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSRepairEnablerNode, PBSRefineryEnablerNode, PBSResearchLabEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, IZoneEnterQueueService, EnqueuePlayer(), GetQueueInfoDictionary(), RemovePlayer(), SendReplyCommand(), Perpetuum.Zones (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), GetTargetUnits(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone(), OnUpdate(), foreach(), CheckDeploymentAndThrow() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Delete(), Channel(), ChannelRepository(), Perpetuum.Services.Channels, Insert(), Update() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, foreach(), BackToList(), OnShowPackagesChanged(), OnIsInDetailChanged(), Perpetuum.AdminTool.ViewModels, SeasonsViewModel(), ShowSeasons() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectInfo(), GetEffectDefaultModifiersDictionary(), foreach(), EffectHelper() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): Mission.cs, GetSlimInfo(), ArgumentOutOfRangeException(), GenerateMissionFromRecord(), LoadIssuer(), switch(), Mission(), InitIssuer() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): LandMine.cs, Perpetuum.Zones.LandMines, UpdateUnitVisibility(), OnUpdate(), LandMine, IsInRangeOf3D(), OnUnitsFound(), AcceptVisitor() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, GetLogEventRecords(), values(), if(), Perpetuum.Services.TechTree, WriteLog(), CreateLogEventFromRecord() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, if(), Perpetuum.AdminTool.Data, Authenticator(), catch(), ToSha1() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), Save(), Perpetuum.Zones.CombatLogs, if(), foreach(), CreateReportData() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, CreateItemRequestHandler(), CreateItem(), Perpetuum.RequestHandlers, using(), HandleRequest(), if() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EnqueueDelete(), AddStat(), Discard(), Perpetuum.AdminTool.ViewModels, RemoveSelectedStat(), OnRowChanged(), Save() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), switch(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest(), foreach() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), ComputeBulkChanges(), foreach(), BuildDelete(), if() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, foreach(), EnergyStateFactory(), Enter(), ActiveEnergyState(), if(), PBSHighwayNode(), WarmUpEnergyState() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), LoadFromClone(), HasDuplicateFields(), Initialize(), foreach(), AddRow() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), ZonePBSFixOrphaned, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, foreach() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, ContentInvariantTests, if(), FROM(), Every_documented_content_invariant_holds(), foreach(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Perpetuum.Tests.Integration.Content (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount(), AcceptVisitor(), ModifyDroneArmorMax(), ModifyDroneDamage(), ModifyDroneHarvestingAmount() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSActiveObjectAction(), PBSCoreTransmitter(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, if(), GetDebugInfo() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), IsExistingIndex(), Perpetuum.Services.MissionEngine.Missions, ToString(), LoadIssuer(), CheckConsistency(), AcceptVisitor() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), AcceptVisitor(), CreateSuccessBeam(), CanUseAndCheckError(), SimpleSwitch, Use() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, catch(), AdministerDelivery(), using(), if(), foreach(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, return(), ZoneSmooth, if(), foreach(), CalculateBufferOffset() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, switch(), Factory(), HandleCombatEvent(), if(), Perpetuum.Zones.CombatLogs, CombatSummary() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, if(), Create(), ToScanResult(), Perpetuum.Zones.Scanning.Results, ToDictionary(), return() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), GetApplicationsByCharacter(), foreach(), GetApplications(), DeleteAll(), Perpetuum.Groups.Corporations.Applications (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, CalculateValue(), Update(), NullProperty(), SetValue(), OnAfterPropertyChanging(), OnPropertyChanged(), OnPropertyChanging() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnPointsPerUnitChanged(), GetEffectiveRateLabel(), if(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, OnUnitScaleChanged() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ProductionComponent(), ProductionLiveComponent, switch(), IsSkipped() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, using(), NpcChatEcho(), if(), HandleMessage(), DirectMessenger() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), ClearPlantsCircle(), Perpetuum.Zones.Terrains, foreach(), CreateGarden(), ClearConcreteCircle(), action() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, PerpetuumException(), ToString(), Perpetuum, SetData(), foreach(), Create() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetCommand(), MessageBuilder(), if(), SetupMessageSender(), ToCorporation(), ToCharacters(), WithError() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, SeasonsView(), RequestBack(), OnLoaded(), if(), InitializeComponent(), Perpetuum.AdminTool.Views (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, GetFriends(), SetFriendSocialState(), Perpetuum.Services.Social, RemoveFriend(), ICharacterSocial, GetFriendSocialState() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, switch(), Perpetuum.Modules.Weapons, UpdateProperty(), CheckAccuracy(), CalculateValue(), AcceptVisitor(), ApplyEffectModifiers() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), HunterPatrolAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), if() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), foreach(), BuildInsert(), ComputeBulkChanges(), BuildDelete(), Perpetuum.AdminTool.Editing (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, LoadAsync(), AutoMarketConfigViewModel(), if(), foreach(), catch(), QueueSave() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAll(), Perpetuum.Accounting.Characters, NotImplementedException(), Remove(), GetAllByAccount(), CachedCharacterProfileRepository() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, if(), foreach(), BuildScanOneTileResultPacket(), using(), Visit(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, RawSqlChange(), Build(), AppendEntityInsert(), foreach(), FormatConfigValue(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, if(), catch(), AsyncProcess(), Perpetuum.Threading.Process, Stop(), Update() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), LoadAllianceInfo(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), IsCorporationDefault() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, HasFlags(), SetFlags(), return(), Perpetuum.Zones.Terrains, Equals() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, ArgumentOutOfRangeException(), TerrainsModule, Load(), foreach(), switch(), Perpetuum.Bootstrapper.Modules (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), PruneInactiveHostiles(), UpdateMovement(), WriteLog(), while(), if(), CoveringAI() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, OnMineralScanned(), RandomizeDirection(), Visit(), if(), Perpetuum.Zones.Scanning.Scanners, foreach() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildInsert(), BuildDelete(), ComputeBulkChanges(), foreach(), RawSqlChange(), Perpetuum.AdminTool.Editing (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, InitializeComponent(), OnCancelClick(), OnDoubleClick(), Perpetuum.AdminTool.Views, OnOkClick(), CategoryFlagsPickerWindow() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetRobotComponentExtensionBonus(), GetAllMajorExtensions(), GetAllSchoolExtensions(), GetAllSparkExtensions(), GetExtensions(), GetAllCorporationExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, EntriesToDictionary(), IsInOperationRange(), GetEntry(), foreach(), CreateItemShopEntryFromRecord(), Buy(), Perpetuum.Services.ItemShop (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetCalibrationDefaults(), if(), Perpetuum.Services.ProductionEngine.ResearchKits, ResearchKit(), IsMatchingWithItem(), GetResearchLevelByDefinition() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdateUnitVisibility(), switch(), UpdatePlayerVisibility(), Perpetuum.Zones.NpcSystem, OnUnitEffectChanged(), OnUnitLockStateChanged(), OnUnitVisibilityUpdated() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Perpetuum.Items.Templates, Init(), RobotTemplateRelations(), foreach(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, WriteLog(), TryGetNode(), RunAction(), AddNode(), if(), GetNodesByArea(), foreach() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, EnqueueAccount(), Start(), Stop(), Perpetuum.Services.Relay, foreach(), RefreshQueue(), catch() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), RefreshNow(), Perpetuum.AdminTool.ViewModels, catch(), AutoMarketViewModel(), CanRefreshNow() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, HasValidLoots(), GenerateLoot(), Perpetuum.Services.Relics, IRelicLoot, GetRelicLoots(), CreateRelicLootFromRecord() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnBalanceUpdating(), CharacterWallet(), GetBalance(), SetBalance(), switch(), Perpetuum.Accounting.Characters (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructure(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor(), if() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), ToDictionary(), Perpetuum.Robots.Fitting, ToGenxyString(), if() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, OnAction(), CreateEffect(), GetProperties(), if(), EccmModule(), Perpetuum.Modules.EffectModules (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), CheckItemEnablerExtensions(), if(), ItemEnablerExtensionChecker(), Perpetuum.Items, CheckExtensions() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), IsMissionRunningWithThisCategory(), IsMissionRunningWithThisCategoryAndLevel(), Perpetuum.Services.MissionEngine, IsCollectorAvailable(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, ContainerFinder(), if(), HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, Redeem(), if(), RedeemableItemInfo(), RedeemDone(), foreach(), CreateFromRecord(), for() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Remove(), ToGenxyString(), Set(), return(), Perpetuum.EntityFramework, Contains(), Clear() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), ApplyEffect(), CheckDeploymentAndThrow(), GetTargetUnits(), foreach(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Vector2(), ReverseTensionedEaseInEaseOut(), DirectionToVector(), DistanceFalloff(), Perpetuum, DirectionTo(), DistanceFromLineSegment() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, AddStandingInfoToDictonary(), IStandingController, PBSStandingController(), Perpetuum.Zones.PBS, IHaveStandingLimit, ToString() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnError(), HandleMessage(), IEventProcessor, OnCompleted(), NotImplementedException(), Perpetuum.Services.EventServices.EventProcessors (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, using(), GetTeleport(), Perpetuum.RequestHandlers.Zone, HandleRequest(), CreateTeleportStrategy(), GetTeleportDescription(), VisitMobileWorldTeleport() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCharacter(), Perpetuum.Common.Loggers.Transaction, Build(), SetInvolvedCharacter(), SetCreditBalance(), TransactionLogEventBuilder, SetCreditChange() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, lock(), TradeService, Perpetuum.Services.Trading, if(), ClearTrade(), AddTrade() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateMemberRole(), UpdateLeader(), GetGangIDByMember(), IGangRepository, DeleteMember(), Perpetuum.Groups.Gangs (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), NpcReinforcementWave(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, IsActivePresence(), DeactivatePresence() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, foreach(), BuildInsert(), if() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Perpetuum.Zones.Intrusion, ToDictionary(), SetOwner(), SaveToDb(), Get(), IntrusionSiteInfo() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, ReprocessSession(), Factory(), foreach(), Perpetuum.Services.ProductionEngine, AddMember(), GetQueryDictionary() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), foreach(), OnTick(), Perpetuum.Zones.Effects, EffectTargetSelector(), OnRemoved(), GetTargets() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Stop(), Update(), Start() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Update(), Start(), ConsolidateStatistics(), ConsolidateStatisticsAsync(), Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), MarketAutoOrdersManager (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), SparkTeleportUse(), Perpetuum.RequestHandlers.Sparks, CheckExtensionLevelAndThrowIfFailed(), if(), HandleRequest() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SendStandingDataChangedToHosts(), StandingHandler(), SetStanding(), StandingsHolder(), if(), GetOrAddStandingHolder(), foreach() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SapAttackerPresence(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), ToString() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), PBSMakeConnection, catch(), if(), HandleRequest(), foreach() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), UnBanAll(), Perpetuum.Services.Channels, UnBan(), GetBannedCharacters(), Ban() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshAllAsync(), LookupCache, Perpetuum.AdminTool.Common, foreach(), RefreshTemplatesAsync(), while() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetMembers(), MembersCount(), foreach(), GetFlockOrThrow(), GetFlock(), Perpetuum.Zones.NpcSystem.Flocks (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, ProcessAreaHelper(), if(), return(), Prepare(), VisitTerraformingOperation(), FillBufferWithCurrentAltitude(), DoTerraform() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Perpetuum.Services.Channels, IsBanned(), GetBannedCharacters(), IChannelBanRepository, Ban(), UnBanAll() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), DynamicArtifactInfo(), Perpetuum.Zones.Artifacts, GenerateArtifactInfo(), if(), NonPersistentArtifactInfo() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, RunSupportModules(), BuildPath(), EnsureLock(), foreach(), if(), UpdateMovement(), while() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), ToDictionary(), ToString(), IsEmpty(), Perpetuum.GenXY, GetHashCode(), FromObject() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): Gate.cs, using(), Gate(), if(), UseGateWithCharacter(), OpenOrClose(), HasAccess(), DeleteAndCleanUp() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, if(), SpawnNpcs(), Scan(), foreach(), Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), DeleteRegisteredMembers(), GetRegisteredMembers() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, GetHashCode(), NewToken(), if(), ToString(), Perpetuum.Zones.Effects, Equals() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, Perpetuum.Zones, SaveBitmap(), SaveBitmapHelper(), CreatePassableBitmap(), CreateBitmap(), Bitmap() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Perpetuum.Players, GetHistory(), NpcDeathLogEvent, if(), WriteLogEventToDb(), PlayerDeathLogger() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), foreach(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), CanRefresh() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), if(), PowerGridProperty(), SimulateFitting(), CpuProperty(), AddProperty(), CalculateValue() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, OnError(), OnRepair(), AcceptVisitor(), if(), OnAction() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): Lock.cs, Update(), Start(), Perpetuum.Zones.Locking.Locks, Cancel(), switch(), LockEventHandler(), Lock() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, Perpetuum.AdminTool.Seasons, CreateNew(), if(), ApplySnapshot(), SeasonSnapshot, SeasonRow() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), ToHomeAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), if() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), CreateWithRandomEID(), PublicContainer, if(), Perpetuum.Containers, GetOrThrow() (+1 more)

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), GenerateNoise(), foreach()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), Clear(), CharacterExtensions(), Remove(), Perpetuum.Services.ExtensionService, if()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), Update(), GetAll(), Delete(), IMineralNodeRepository

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Equals(), ExtensionBonus(), GetHashCode(), ToDictionary(), Perpetuum.Services.ExtensionService, if()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), InterzonePresenceManager(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), Update(), Stop()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), HandleRequest(), GetMissionLog(), MissionLogList

### Community 834 - "Entity (Community 834)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, Perpetuum.Zones.DamageProcessors, CalculateKersValue(), foreach(), CalculateAbsorbedDamage(), while(), TakeDamage(), ProcessFirstDamage()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, Perpetuum.RequestHandlers.Trades, lock(), TradeSetOffer(), HandleRequest(), catch(), CheckTradersAndThrowIfFailed()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), using(), ZoneDrawRamp, RampSample, PerpetuumException()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), ToString(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), if()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), PerpetuumException(), LoadItemAndResearchKit(), return(), if()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), RecalculateAsync(), LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), PresenceRow(), PresenceSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, Perpetuum.AdminTool.Packages, return(), while(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, if(), BuildAndAddToZone(), PopRelic(), SAPRelic, SetOutpost()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddAutoMarketItemWindow(), if(), InitializeComponent()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, Sender(), SendSafeSpawnPoints(), AddSafeSpawnPoint(), HandleRequest(), if()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, RegisterDamage(), SetRenewRequired(), SetupEffect(), Perpetuum.Modules.AdaptiveAlloy, while(), switch(), Unequip()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Get(), CreateMtProductFromRecord(), Perpetuum.Accounting, MtProductRepository, if(), GetAll()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterSelfDestructAI(), ToHunterPatrolAI(), ToHunterRetreatAI(), ToHunterApproachAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, CachedReadOnlyRepository(), Get(), GetAll(), Perpetuum, Remove(), NotImplementedException()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), Perpetuum.Modules, if(), EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, ApplyEffectModifiers(), AddEffectModifier(), OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties, if(), CalculateValue()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, SetBalance(), OnBalanceUpdating(), CorporationWallet(), GetBalance(), OnCommited()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), if(), AddLanguageWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), PayReward(), PayAsArtifact(), if(), MissionTargetRewardCalculator(), Log(), PayAsMineral()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, HandleRequest(), if()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage(), HandleRequest(), if(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), catch(), CanRefresh(), var(), RefreshAsync(), TotalIn()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, switch(), return(), Load(), if(), NpcsModule

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, OnDefinitionNameChanged(), LoadFromClone(), BasicPanelViewModel(), OnCategoryFlagsChanged(), SuggestName(), SuggestDescriptionToken(), Perpetuum.AdminTool.NewItem

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), foreach(), ExtensionRevert, if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetHomogeneousPosition(), DecorDescription, FindQuaternionRotation(), FindQuaternionRotationAndMirror(), ToDictionary(), Perpetuum.Zones.Decors, GetServerPosition()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), SubAmount(), ICentralBank, CentralBank, AddAmount(), Perpetuum.Common

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, foreach(), Command(), CheckArguments(), Perpetuum, ToString(), if()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), if()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), CalculateSlope(), if(), OnAltitudeAreaUpdated(), SetValue(), return(), Perpetuum.Zones.Terrains

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Send(), Receive(), ITcpConnection, Disconnect(), Perpetuum.Network

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectEventHandler(), EffectFactory(), ApplyTo(), AppendToStream(), Update(), Perpetuum.Zones.Effects, OnTick()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Update(), TryPriorityStrategy(), SentryTurretCombatAI(), InitSelector(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, for(), action(), default(), while(), return(), Perpetuum, IsNullOrEmpty()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), ListenerHelper(), catch(), AcceptSocketCallback(), Perpetuum.Network, if()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, LoginViewModel(), Cancel(), LoginAsync(), Perpetuum.AdminTool.ViewModels, switch(), OpenSettings()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), SessionCountWriter(), Perpetuum.Services.Sessions, Stop(), Start()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), catch(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), if()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), Perpetuum.Items.Templates, RobotTemplateReader, CreateRobotTemplateFromRecord(), Get(), GetAll()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, foreach(), AcceptVisitor(), BlurTerraformingOperation(), if()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, AcceptVisitor(), if(), return(), SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, ApplySnapshot(), CreateNew(), Perpetuum.AdminTool.Npc, FlockSnapshot, RefreshOriginalFromCurrent(), FlockRow()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendStartProgressBar(), SendPacket(), foreach(), Perpetuum.Players.ExtensionMethods, SendEndProgressBar()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), GetRandomTargetPosition(), if(), TeleportDescription, Perpetuum.Zones.Teleporting, ToDictionary()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, GetAll(), Delete(), IChannelRepository

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), OnIsLoadingChanged(), catch(), OnCategoryFilterChanged(), AutoMarketOrdersViewModel(), Perpetuum.AdminTool.ViewModels

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors, SensorDampenerEventArgs, KillingBlowEventArgs

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, MoveToTrash(), IsItemTrashed(), Get(), Trashcan, return(), Perpetuum.Containers.SystemContainers

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException(), Undock, Perpetuum.RequestHandlers, if()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RelocateItem(), SendUpdateToOwnerAsync(), RobotInventory, Perpetuum.Robots, AddItem(), AcceptVisitor(), ReloadItems()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), Log(), IRoamingPresence, RoamingPresence(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RobotTemplateRelationSnapshot, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), switch(), IsAnyPrivilegeSet(), IsAdminOrGm(), IsAny(), Perpetuum

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch(), GetUseResult()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Create(), AcceptVisitor(), return(), InfiniteBoxContainer, Perpetuum.Containers, if()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, Perpetuum.Zones.Effects, OnTick(), if(), OnRemoved()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, if(), foreach(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName(), LoadPlantRulesWithOverrides()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), Start(), TimeKeeper(), SetStart(), Perpetuum.Timers, Reset()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnApplyEffect(), GetTargetUnits(), foreach(), CollectCoreConsumption(), Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), PBSEffectEmitter

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), if(), CorporationRentHangar(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddTechTreeRow(), AddEnablerExtension(), AddResearchCost(), var(), Perpetuum.AdminTool.NewItem, Initialize(), LoadFromClone()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Reset(), Perpetuum.Timers, Extend(), ToString(), Update(), TimeTracker()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, GetAllByAccount(), GetAll()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, if(), GangLeave(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, UnitProperty(), Perpetuum.Units, if(), foreach(), CalculateValue(), IsRelated()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, if(), _action(), CreateWithRandom(), Update(), TimerAction(), Perpetuum.Timers

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), TechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), GetHistory(), CorporationLogger(), Factory(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, if(), HandleRequest(), foreach(), SparkSetDefault(), Perpetuum.RequestHandlers.Sparks, using()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendTopScoresToPacket(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), OnModuleUse()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, using(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, GetCommands(), foreach(), CommandsModule, Load()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, foreach(), DeleteRelatedExtensions(), ToDictionary(), Spark, Perpetuum.Services.Sparks, SetRelatedExtensions()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, HunterSelfDestructAI(), Enter(), Update(), RepathToTarget(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, if()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetFacilityInfo(), GetAdditiveComponent(), foreach(), return(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus(), GetMaterialMultiplier()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnSaveClick(), while(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), NpcLootView(), OnReloadClick()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, RandomMovement(), if(), Perpetuum.Zones.Movements, Update(), SelectRandomDirection(), Start()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, return(), ParsePartIds(), PartRef(), ExportAsync(), Perpetuum.AdminTool.Export, while(), var()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), Perpetuum.Services.ProductionEngine, ProductionCost, IProductionCostReader

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Exit(), Enter(), AttackHostile(), SelectPrimaryTarget()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), NpcSafeSpawnPointsRepository(), GetAll()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, StackItems, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), if(), CheckTargetConsistency(), SetTargetPosition_ConfigTarget(), switch(), PerpetuumException(), ResetMyDictionary()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, Stop(), SessionManager(), OnSessionAdded(), GetByCharacter(), Add(), GetByAccount(), if()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), ISafeSpawnPointsRepository

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Update(), TryActiveModule(), Visit(), ModuleActivator(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, CreateArtifactScanner(), BuildScanArtifactResultPacket(), Visit(), Perpetuum.Zones.Scanning.Scanners, using(), foreach()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), ItemShopBuy, if(), HandleRequest()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), using(), if(), HandleRequest(), CorporationVolunteerForCeo(), Perpetuum.RequestHandlers.Corporations

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteAndInform(), if(), DeleteInsurance(), IsInsured(), SendInsuranceListToCharacter(), return(), InsuranceHelper()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, Perpetuum.Services.Channels, HasRole(), ChannelMember(), ToString(), WithRole(), ToDictionary()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToString(), ToDictionary(), Update(), OnMemberDead(), GetRespawnTime(), GetNextSpawnTime(), Perpetuum.Zones.NpcSystem.Flocks

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, INpcPresences, HasActivePresence(), GetNextPresence(), GetAllActivePresences(), GetActivePresence()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, InitItems(), EntitiesModule, foreach(), Perpetuum.Bootstrapper.Modules, NamedParameter(), Load()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests(), Invoke(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Perpetuum.Tests.Regression, PresenceWithNoFlocks()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), Npc(), SearchForMissionOwnerAndSubmitKill(), IsHostile(), EnqueueKill(), if(), IsWalkable()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), Stop(), UpdateLoop(), Perpetuum.Threading.Process, AddProcess(), RemoveProcess(), Start()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), DoDecay(), if(), Perpetuum.Zones.Intrusion, OutpostDecay(), ResetDecayTimer()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), CreateFromRecord(), NpcReinforcements(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter(), GetHistory(), Format(), Log()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest(), foreach(), MarketInsertAverageForCF()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateSuccessBeam(), CreateInteractionBeam(), catch(), AcceptVisitor(), using(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), if(), GetTerminalPositionsFromZone()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), FromCurrentTime(), if(), Perpetuum.Services.Daytime, GetDayState(), GameTimeInfo()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, CreateSingleBeamToPositions(), CreateAlignedDebugBeam(), builderAction(), SendBeamsToPlayer(), Perpetuum.Zones, for(), foreach()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository.cs, GetForUpdate(), Get(), ClearExpired(), Perpetuum.Services.EventServices, Save(), IServerWideEpBonusRepository

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, if(), foreach(), for(), ProcessEnquedAreas(), ProcessStuff(), Init(), PBSHighwayHandler()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): Transactional.cs, SetValue(), Rollback(), Transactional, Perpetuum.Data, Commit(), GetValue(), Prepare()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, IsBlocking(), if(), GetNextState(), ToDictionary(), while(), Perpetuum.Zones.Terrains.Materials.Plants, PlantPhase

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangDelete()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), if(), LoadPlayerAndSendReply(), lock(), SendReplyCommand(), ZoneEnterQueueService(), while()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactLoots(), CreateArtifactFromRecord(), GetArtifactInfo()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, KioskSubmitItem, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult(), Compute(), EquipmentSetBonusCalculator(), if(), foreach()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), while(), SetPrimaryUpdateDelay(), if(), BuildPath(), CombatDroneAI(), SetLock()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, foreach(), ApplySetEffect(), Perpetuum.Robots.EquipmentSets, SetBonusEffectApplicator, Update(), if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, GetByName(), AcceptVisitor(), return(), SystemContainer(), if(), Perpetuum.Containers.SystemContainers

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder(), while(), FindPositionWithinIsland(), Find(), if()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Entry(), Describe(), CategoryFlagsCatalog(), if(), Perpetuum.AdminTool.Entities, foreach()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), SetArea(), Perpetuum.Zones.Terrains, GetValue(), GetArea(), ILayer

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), Perpetuum.RequestHandlers, RedeemableItemRedeem(), HandleRequest(), foreach(), if()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, HandleRequest(), ActivityEvent(), Perpetuum.RequestHandlers.Markets, MarketBuyItem(), using(), if()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), IsRelated(), CalculateValue(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GetNextArtifactType(), GenerateArtifacts(), foreach(), FindArtifactPosition(), Perpetuum.Zones.Artifacts.Generators, while(), HasArtifacts()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), GetMaximalQuantity(), PerpetuumException(), Perpetuum.Containers, LimitedCapacityContainer

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseSpawnState(), OnSpawned(), GrowthState(), GrowSpawnState(), for(), NPCBaseGrowthState(), if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), RemovePlayerInfo(), OnUpdate(), Perpetuum.Zones.Intrusion, IncrementPlayerScore()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToDictionary()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, InitializeComponent(), if(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), OnOkClick(), OnCancelClick()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, DoHarvesting(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule(), OnAction(), if()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, OnTargetScanned(), BuildScanResultPacket(), if(), foreach(), ScanItems(), UnitScannerModule, Perpetuum.Zones.Scanning.Modules

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ILootGenerator, Perpetuum.Services.Looting, ISplittableLootGenerator, GetGenerators(), Generate(), GetInfos()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, foreach(), catch(), DockAll(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Create(), AnonymousProcess(), Update(), Start(), Stop(), Perpetuum.Threading.Process

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, MineralScanResultMove, using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Insert(), Delete(), Get(), CreateVolunteerCEOFromRecord(), Perpetuum.Groups.Corporations, Update(), NotImplementedException()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), Load(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), TranslationsViewModel(), Save()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), ClearVolunteer(), AddVolunteer(), catch(), using(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Update(), Stop(), Report(), Perpetuum.Services.Sessions, Start(), StaleOnlineFlagCensus()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Stop(), Start(), Update(), Perpetuum.Services.PathFind, for(), EnqueuePathFinding(), ProcessPathFindingQueue()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, MineralScanResultDelete, using(), if(), HandleRequest(), foreach()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), foreach(), AddSetThresholdViewModel(), if(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TryInvokeStrategy(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetRandomTile()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework, LoadOrThrow(), foreach()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), if(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), Build(), EffectBuilder(), WithOwner(), WithPropertyModifier(), if(), WithDuration()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), public(), Perpetuum.Services.EventServices, DiscordPinStateRepository, if()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, LotteryItem(), AcceptVisitor(), if(), PickRandomItem(), WeightInfo(), Perpetuum.Items

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), for(), if()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Start(), foreach(), catch(), Perpetuum.Accounting, Update(), using(), Stop()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, foreach(), FittingPresetApply(), Perpetuum.RequestHandlers.FittingPreset, using(), if(), HandleRequest()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, in(), ClearLog(), ContainerLogEntry, and(), SaveToDb(), Perpetuum.Containers, LogsToDictionary()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), SetFlags(), return(), Equals(), BlockingInfo(), Perpetuum.Zones.Terrains

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, HandleRequest(), GateSetName, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, if()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), Enqueue(), while(), PriorityQueue(), TryDequeue(), Perpetuum.Collections

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), Mix(), IsZero(), IsApproximatelyEqual(), Clamp(), if(), IsInRange()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), Perpetuum.Server, DisplayException(), catch(), foreach()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), Perpetuum.Tests.Unit, SessionDiagnosticsTests, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ToBool_is_true_only_above_zero(), ValueTypeExtensionsTests, Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), Perpetuum.Tests.Unit, Min_returns_the_lower_of_the_two()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): EPBonusEventService.cs, Update(), Start(), Perpetuum.Services.EventServices, Activate(), GetBonus(), CalculateNextState(), GetTimeRemained()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitTileChanged(), OnUpdate(), Perpetuum.Zones.NpcSystem, OnEnterZone(), AddLock(), AcceptVisitor(), OnUnitEffectChanged()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AddProperty(), AcceptVisitor(), SetupEffect(), TargetPainterModule(), Perpetuum.Modules.EffectModules, if()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, InitializeComponent(), AddSetThresholdWindow(), if(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, CreateNew(), ApplySnapshot(), NpcLootSnapshot, NpcLootRow()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), HandleRequest(), SparkTeleportSet(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), GetAll(), GetDestinationZones(), foreach(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, if(), TeleportToAnotherZone(), Factory()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), PerpetuumException(), CreateTMCoin(), AddInfoToDictionary(), CreateASICoin(), if(), Perpetuum.Services.ItemShop

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), if(), Perpetuum.AdminTool.Common, Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, LoadCorporateInfo(), FlushCache(), Get(), GetAnyInfoDictionary(), ToDictionary(), RemoveFromCache(), Perpetuum.Groups.Corporations

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, IsInRange(), LineTo(), for(), GetAngle(), if()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), AutoMarketRawMaterialsViewModel(), catch(), CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), Perpetuum.AdminTool.ViewModels, foreach(), ComposeValue(), AttributeFlagsPickerViewModel(), BitItem()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), if(), foreach(), AddAutoMarketItemViewModel(), MatchesFilter()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), Close(), if(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views, SeasonWizardWindow()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), Perpetuum.Zones.NpcSystem.Flocks, PerpetuumException(), LoadAllConfig(), Insert(), Get(), foreach()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), Update(), OnPresenceExpired(), LoadAll(), Factory(), GetPresences()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, AcceptVisitor(), DoExtractMinerals(), RemoteControlledDrillerModule(), Perpetuum.Modules, if(), OnAction()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, GetTrainingCorporation(), AcceptVisitor(), Perpetuum.Zones.Training, TrainingDockingBase(), return(), if()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), Update(), Perpetuum.Services.MarketEngine, if(), foreach(), MarketRobotPriceWriter()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), AwardPseudoThreats(), AddOrRefreshExisting(), IPseudoThreatManager

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, HandleRequest(), GangKick(), if(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangSetRole()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), Save(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, VisitGravelLayer(), GenerateMineralNode(), Execute(), if()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), if(), CharacterCleaner(), CleanUp(), Perpetuum.Accounting.Characters, MissionForceAbort()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), AcceptVisitor(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules, MineDetectorModule()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, Perpetuum.Tests.Fakes.Data, if(), FromRows(), Empty(), ArgumentException(), foreach()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, catch(), GetAll(), CreateUnit(), Perpetuum.Zones.ZoneEntityRepositories, if(), ZoneUnitReader()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangSetLeader(), if()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithFalloff(), WithOptimalRange(), WithDamage(), WithAttacker(), if(), WithExplosionRadius()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), Perpetuum.RequestHandlers.TechTree, using(), HandleRequest(), foreach(), if()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), SetFriendSocialState(), Perpetuum.Services.Social, foreach(), GetFriends(), GetFriendSocialState(), RemoveFriend()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddSetMemberWindow(), InitializeComponent(), if()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfoLocally(), SignalParticipationAsync(), MissionHandler(), if()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), Visit(), PerpetuumException(), if(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), MissionLocation()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), while(), StartMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), StartAsync()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), DeliveryHelper(), AddKeys(), if(), Factory()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), if(), switch(), VisitTeleport(), ValidatePlayer(), VisitMobileTeleport(), TeleportUse()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SendQueueInfoToWaitingClients(), SignInInfo(), lock(), if(), DequeueAccountInfo(), LoginQueueService()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, TargetBlinderModule(), if(), AddProperty(), AcceptVisitor()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, Get(), CreatePresenceConfigurationFromRecord(), if(), GetAll()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToDictionary(), ToString(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), SetTargetDefinition(), SetComponentsFromRunningTargets()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, InitializeComponent(), AddPresenceRowWindow(), foreach(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, RobotTemplateRelationsView(), while(), InitializeComponent(), OnAddClick(), OnReloadClick(), Perpetuum.AdminTool.Views, OnSaveClick()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, LoadAsync(), AutoMarketTradeListViewModel(), catch(), AddItem(), Remove(), QueueSave(), Perpetuum.AdminTool.ViewModels

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceRepository(), LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceLoad, Perpetuum.AdminTool.Npc

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetRobotComponentExtensionBonus()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, return(), IsRobotNotAllowed(), if(), foreach(), EquipModule(), ChangeModule(), InitModules()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), AddFlockRowWindow(), foreach(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), ToString(), Perpetuum.Services.Insurance, InsurancePayOut(), if(), InsuranceDescription

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): Robot.cs, ResetTimer(), StopAllModules(), if(), foreach(), CheckEnergySystemAndThrowIfFailed(), GetRobotComponent(), InitComponents()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitLock()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogFormatter, ChatLogEvent(), LogMessage(), Perpetuum.Common.Loggers, Format()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), if(), GetLineOfSight(), ExpiringLosHolder(), Perpetuum.Units

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, for(), if(), GoodiePack, ToDictionary()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, foreach(), DefaultZoneUnitReader(), if(), GetAll()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, if(), HandleRequest(), using(), ProductionLineStart(), Perpetuum.RequestHandlers.Production

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), EnergyStateFactory(), foreach(), if(), WarmUpEnergyState(), ActiveEnergyState()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, HandleRequest(), CharacterWizardData(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters, LoadCwData()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onError(), _onNext(), _onCompleted(), AnonymousObserver()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAllByPresence(), GetAll(), Delete(), FlockConfigurationRepository(), cast(), if()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): Module.cs, Module(), OnUpdateProperty(), foreach(), AddProperty(), ApplyRobotPropertyModifiers(), if()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, if(), HandleRequest(), AccountOpenCreate(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers, AccountConfirmEmail(), HandleRequest()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), _calculator(), HeuristicCalculator(), Perpetuum.PathFinders, Calculate()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), CopyToClipboard(), SaveAs(), Perpetuum.AdminTool.Export, ExportScriptViewModel()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionReset(), if()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), EconomyNicFlowView(), OnFirstLoaded(), await()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, InsertToDb(), DeleteFromDb(), GetAllByCharacter(), Convert(), Converter, Perpetuum.Groups.Corporations.Applications

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AddNpcLootRowWindow()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), RandomResearchKit(), IsMatchingWithItem()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Perpetuum.Zones.ZoneEntityRepositories, Update(), IZoneUnitRepository, Insert()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Create(), TryUseStrategy()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, IsActivePresence(), Perpetuum.Zones.NpcSystem, DeactivatePresence(), SetActivePresence(), INpcPresence

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), Perpetuum.Groups.Gangs, GetInvite(), if(), RemoveInvitesByGang()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), Stop(), foreach(), Perpetuum.Groups.Gangs, RemoveInvite(), OnGangDisbanded()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, Perpetuum.Services.Sessions, DescribeStaleLogin(), DescribeClosing(), Seconds(), DescribeCensus()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), foreach(), Perpetuum.Services.Looting, GetInfos(), Generate()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), HandleRequest(), AccountDelete(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, MarketGetInfo, foreach(), HandleRequest(), catch()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, HandleRequest(), AccountGet(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountUnban()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), OnCreateClick(), NewTemplateWindow()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport(), VisitTeleport(), Perpetuum.Zones.Teleporting

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcSetSafeSpawnPoint

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), KioskInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Perpetuum, DivideTicks(), Divide(), Average(), Max()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Perpetuum.Tests.Unit, StaleOnlineFlagsTests(), Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_reports_how_many_it_cleared()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), ExecuteTerraforming(), if(), return(), DisplaySlopesFromBuffer(), FillBufferWithCurrentAltitude()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, DatabaseFixture(), Perpetuum.Tests.Integration.Infrastructure, if(), InvalidOperationException(), OpenConnection()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_database_accepts_a_connection(), The_connection_string_comes_from_perpetuum_ini(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, ComputeAmountOnDead(), GetByTargetDefinition(), ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), OnApplyingEffect(), AcceptVisitor(), CanApplyEffect(), OnError()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, if(), CalculateEp(), GathererModule(), Perpetuum.Modules, OnGathererMaterial()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor(), AddProperty()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), ProximityProbeRegisterSet()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, CategoryFlagsMask(), RobotTemplateSlotViewModel(), while(), PopulateModulePicks(), OnModuleDefinitionChanged()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), if(), SocialDeleteFriend, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), GetFinishedAndLastMissions(), if(), TriggeredMissionStart(), SelectAndStartConfigMission(), SelectAndStartRandomMission()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, Perpetuum.RequestHandlers.Characters, using(), if(), HandleRequest(), CharacterDelete()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, ItemRepairer, foreach(), Repair(), Visit()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), NewEntityWindow(), OnCancelClick(), OnCreateClick(), Perpetuum.AdminTool.Views

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetDefaultPrice(), Perpetuum.Items, LoadPrices(), GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, if(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, foreach(), Add(), Update(), TimerList

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Create(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TakeTransportAssignment(), TransportAssignmentTake, HandleRequest()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository, Insert(), GetAll()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), if(), Perpetuum.RequestHandlers.Corporations, CorporationInviteReply(), HandleRequest()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), GetAllActivePresences(), HasActivePresence(), GetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Init(), WriteToSql(), ToDictionary(), Perpetuum.Services.ProductionEngine, for(), Factory()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, GangInviteInfo(), if(), ForceRemove(), Update()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), Identifier(), Perpetuum.AdminTool.Editing, OfNullableLong(), OfNullableInt()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), ToBytes(), Perpetuum, ToString(), Message()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), GetInvites(), Perpetuum.Groups.Gangs, RemoveInvite(), IGangInviteService

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), FieldTerminalInfo

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), while(), Perpetuum.AdminTool.Views, SeasonDetailView(), OnBackClick()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, GetAllPublicDockingBases(), if(), return(), UnitHelper(), DockingBaseHelper(), CreateUnit()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, while(), if(), for(), foreach(), LayerFileIO(), CreateTerrainDataFilename()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), Delete(), DefaultZoneUnitRepository(), Insert()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), Perpetuum.Data, if(), FindUnsupportedKeywords(), foreach()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Arm(), IsArmed(), if(), Detonate(), Perpetuum.Zones.Effects

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, GetProperties(), CreateEffect(), UpdateAllProperties(), ShieldHardenerModule()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), HandleRequest()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, incrementLifeSpan(), if(), SetLoots(), SetAlive(), using(), PopRelic()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, for(), Perpetuum.RequestHandlers.Zone, ZoneRestoreOriginalGamma, if(), HandleRequest()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), Perpetuum.Zones.NpcSystem, if(), GetBossInfoByFlockID(), CreateBossInfoFromDB()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Factory(), MiningLogEntry, EnqueueMiningLog(), Update(), while(), Perpetuum.Zones

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountBan(), PerpetuumException()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), AddKeyWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackersRepository, CreateSapAttackersSpawn()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), if(), CheckDeploymentAndThrow(), OnDead(), UpdateVisibility(), IsDetected()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), using()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), CheckPlayersInRange(), foreach(), UpdatePlayerScores(), if(), CheckInactivePlayers()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), InsertArtifact(), values(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), AddSafeSpawnPoint(), HandleRequest(), NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateSessions(), UpdateUnits(), MeasureUpdate(), if(), UpdatePlayerPresence(), foreach()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToGuardCombatDroneAI(), Update(), Enter()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Perpetuum.Data, InDoubt(), Rollback(), Prepare(), _onCommit(), Commit()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), Visit(), ProfitingOwnerSelector, if(), Perpetuum.Services.MarketEngine

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), if(), LoadSettingsFromFile(), Perpetuum.Common, foreach()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInProgressCorporation(), foreach(), if()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), GetAll(), CheckStanding(), if(), ItemShop(), UpdateGlobalPurchaseCount()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, if(), ChannelCreateForTerminals(), foreach(), HandleRequest()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetMaxRegisteredCount(), CharactersRegisterHelper(), ReloadRegistration(), GetRegisteredCharacters(), Perpetuum.Zones.PBS

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnTargetDefinitionIdChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), UpdateHighScore(), where(), Perpetuum.Services.HighScores, HighScoreService, GetHighScores()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, Add(), ChangeQueue, Clear(), AddNewEntityName()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), Perpetuum.Log.Loggers, switch(), Log(), lock()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), Perpetuum.Log, DebugWarning(), Logger(), Exception(), DebugInfo()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetThresholds(), Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetSetIdsForDefinition()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), if(), DiscordIntegrationMessage(), ChannelManager(), foreach(), UpdateChannel()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), Perpetuum.Modules.Weapons, AddProperty(), FirearmWeaponModule(), CheckAccuracy()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdminCommand(), IsAdmin(), Perpetuum.Services.Channels.ChatCommands, TryParseAdminCommand(), commandMethod()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetAccess

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, AddInfoToDictionary(), GetUnlockedNodes(), CachedTechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), AcceptVisitor(), IntrusionScannerAmmo(), if()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ClearTrade(), AddTrade(), Perpetuum.Services.Trading, ITradeService, GetTrade()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), foreach(), SelectRandomFlockByPresence(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, if(), ConsumeAmmo(), CoreBoosterModule(), OnAction(), Perpetuum.Modules

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnSpawned(), OnPresenceExpired(), OnUpdate(), if(), foreach(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), SendMailStatusAsync(), using(), ExpiringPBSDockingBase(), if(), BuildStatusMessage()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, ArenaRelic, Perpetuum.Services.Relics.Relics, SetAlive(), if(), PopRelic()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Perpetuum, Check(), Argument(), if()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, CompareTo(), VisitOreLayer(), while(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), using(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): Trade.cs, Factory(), SetOffer(), SendFinishCommand(), Perpetuum.Services.Trading, TransferItems(), GetItems()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), if(), DrawEnvironmentWithMirrorAndTurns(), foreach(), using()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, ProximityProbeRemove, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, Perpetuum.Services.ProductionEngine, OutpostResearchLab, OutpostRefinery, OutpostPrototyper, OutpostMill, OutpostRepair

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), ModifyRespawnMultiplier(), NormalFlock(), Log(), if(), CreateMemberInZone()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), Remove()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), Perpetuum.Accounting, IAccountRepository, GetBySteamId(), Get()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), using(), PollAnswer, if(), Perpetuum.RequestHandlers

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), AddEffect(), IZoneEffectHandler

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo(), PerpetuumException(), if(), HandleRequest()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), MissionTargetInProgress(), WriteSuccessLog(), PerpetuumException(), if()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), Perpetuum.Zones.Effects, InvulnerableEffect, OnRemoved(), OnTick()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), using(), for(), Perpetuum, action()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), HandleRequest(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, using()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), Perpetuum.Zones, GetPlayer(), GetCharacters(), GetPlayerOrThrow()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifacts(), IArtifactReader, GetArtifactInfo()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, if(), Perpetuum.Threading, fixed(), while(), Update()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, foreach(), HandleRequest(), ZoneDrawDecorEnvByDef, catch(), Perpetuum.RequestHandlers.Zone

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithTargetPosition(), WithPosition(), if(), BeamBuilder(), WithDuration(), WithSourcePosition()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterRename()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), BaseGetMyItems(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), TerrainDegradeOperation()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, if(), SetParameter(), foreach(), ExecuteHelper(), Execute(), DbQuery()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), CoTEffect, if(), SetCorePerTick(), Perpetuum.Zones.Effects

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckPvpState(), CheckActiveModules(), CheckCombatState()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), EntityDefaultOptions(), return(), Position(), Perpetuum.EntityFramework

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, if(), BuildCommand()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), using(), HandleRequest(), TechTreeResearch, Perpetuum.RequestHandlers.TechTree

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), using()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, IsVisible(), GetAveragePriceByMarket(), CreateCollector(), GetBaseEid(), InsertAveragePrice(), Perpetuum.Services.MarketEngine

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), GetInsurancePrice(), foreach(), if(), return(), InsuranceBuy()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, CreatePresence(), GetPresences(), IPresenceManager, AddPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnPropertyChanged(), OnNameChanged(), OnItemCountChanged(), OnSeasonCountChanged()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, if(), ValidateStep1(), ScoringModeOption(), OnPropertyChanged(), ActivityTypeOption(), foreach()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), ItemShopList(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, HasDuplicatePointTypes(), foreach(), RemoveTechTreeRow(), RemoveResearchCost(), if(), RemoveEnablerExtension()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), Perpetuum.RequestHandlers.Extensions, if(), HandleRequest(), ExtensionBuyEpBoost()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), SendAllPresetsToCharacter(), FittingPresetSave()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_price_recalculation_procedure_exists(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data, InsuranceQueryTests, The_insurance_prices_query_runs_and_returns_the_expected_columns()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnConfirmClick(), InitializeComponent(), OnCancelClick(), ConfirmSqlWindow(), Perpetuum.AdminTool.Views

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), TeleportDescriptionBuilder(), SetTargetZone(), SetType(), SetSourceZone(), SetTargetTeleport()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, catch(), Perpetuum.Host, OnStateChanged(), HostStateService, if()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), if(), ArmorHardenerModule, Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, if(), CorporationSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, if(), InitializeComponent(), OnLoaded(), EconomyInsuranceView()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Refresh(), LoadAsync(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel(), foreach()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), ZoneStorage, Perpetuum.Zones, Get(), GetNameByZoneId()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), if(), Perpetuum.AdminTool.Common, EnumIntConverter, ConvertBack()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, InitializeComponent(), if(), Perpetuum.AdminTool.Views, PackagesView(), OnReloadClick()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, Perpetuum.Zones.ProximityProbes, AcceptVisitor(), OnUnitsFound(), GetNoticedUnits(), UpdatePlayerVisibility(), ProximityProbe

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, using()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), HandleRequest(), if(), IntrusionSAPGetItemInfo

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), Initialize(), ServerWideEpBooster, Perpetuum.Items, AddProperty()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), ProductionLineSetRounds(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), for(), CreateFlockConfigurationBuilder(), DirectPresence(), LoadFlocks(), Perpetuum.Zones.NpcSystem.Presences

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), ProcessNpcThreats(), if(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSRenameNode, if(), HandleRequest()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), foreach(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, if(), InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketView(), OnFirstLoaded()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), catch(), foreach(), Perpetuum.AdminTool.ViewModels, PresenceFlocksViewModel()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), using(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, GangInvite(), if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterPatrolAI(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, GetDefinitionConfigDict(), HandleRequest(), GetDefinitionConfigUnits(), return()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), SparkHelper(), if(), UnlockSpark(), CreateSparksListMessage(), CreateUnlockedSparkFromRecord()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper(), GetWorldTargets(), foreach(), if()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), if(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, Update(), while()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, foreach(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketFlush()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Clear()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), PerpetuumException(), BuildCommand(), Perpetuum.Common.Loggers, Log()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, if(), DeleteAllRegistered(), ToDictionary(), foreach(), CorporationDocument(), CorporationDocumentConfig()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, AcceptVisitor(), if(), GetTeleportDescriptions()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, HandleRequest(), if(), MissionDeliver(), using(), Perpetuum.RequestHandlers.Missions

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), IsBetween(), return(), Perpetuum, ToString(), FromDelta()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, HasFlag(), Perpetuum.ExportedTypes, return(), EntityAttributeFlags(), SetFlag()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), if(), Perpetuum.Zones.Teleporting, ToDictionary(), SelectMany()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, foreach(), using(), Perpetuum.RequestHandlers, HandleRequest(), switch(), TryGetRobotFromZone()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Start(), Stop(), IProcess, Perpetuum.Threading.Process, Update()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, Perpetuum.Services.MissionEngine.Missions, if(), FromRecord(), InsertToDb()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, NpcReinforcementSpawner(), SpreadAggro(), UpdateAggro(), CleanupAllAttackers(), if(), foreach()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), if(), Perpetuum, Factory, TryCreate()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), RebuildPickItems(), RefreshFilter(), if(), foreach(), catch()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), if(), CorporationDropRoles

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), WithStrategy()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, if(), InsertMember(), NotImplementedException(), foreach(), GangRepository(), PerpetuumException()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, HandleRequest(), if(), ZoneSetRuntimeZoneEntityName, using(), Perpetuum.RequestHandlers.Zone

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, EventListenerService(), catch(), lock(), if(), NotifyListeners(), PublishMessage()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), GetKioskInfo(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), HandleRequest(), if(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Get(), Perpetuum.Robots.Fitting, GetAll(), Insert(), CharacterFittingPresetRepository()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), if(), MarketGetDefinitionAveragePrice(), PerpetuumException()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, foreach(), Perpetuum.Zones.Intrusion, IncrementNpcScore(), OnDamageTaken(), IncrementPlayerScore(), OnTakeOver()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), while(), Factory(), HarvestLogEntry, EnqueueHarvestLog(), Perpetuum.Zones

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), ShowPackagesPanel(), LoadAsync(), NavigateToSeason(), OnPropertyChanged(), NewSeason()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), ExpireWave(), DoBeams(), DoSpawning(), CheckReinforcements(), OnSpawning()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), Perpetuum.Items, ItemPacker, foreach(), if(), Pack()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, action(), Perpetuum.Zones.NpcSystem.Flocks, WithIDGenerator(), FromDictionary(), Factory(), SetHomeRange()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, AddProperty(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, StealthModule(), SetupEffect()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnAction(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, ModifyValueByReactorRadiation(), OnError()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionStart(), if(), using()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), LoadAccount(), if(), Perpetuum.RequestHandlers, SignInSteam()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), using(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, OnPropertyChanged(), HasValue(), if(), Perpetuum.AdminTool.Translations

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), if(), OnSubscribe(), Subscribe(), Perpetuum.Services.Daytime, Update()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetCharacterHighScores(), IHighScoreService, Perpetuum.Services.HighScores, GetHighScores(), UpdateHighScore()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnAddClick(), AddTemplateRelationRowWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, if()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, AddWithStack(), AddMany(), if(), foreach()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), Perpetuum.RequestHandlers, GetMyKillReports, HandleRequest(), return()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Load(), Perpetuum.AdminTool.Settings, if(), AppSettingsStore, Save()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree, TechTreeInfoService

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, if(), AcceptVisitor(), ProduceDirection(), LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), foreach(), if(), NeuralyzerModule(), Perpetuum.Modules

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneNpcFlockSet()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, AddGenerator(), CompositeArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators, foreach(), GenerateArtifacts()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, if()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsBlocked(), ClearPlantBlocking(), DamageToPlantOnArea(), IsPassable(), for(), if()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, TryGetValue(), Perpetuum.Collections, CopyTo(), ContainsKey(), Clear(), Contains()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), switch(), foreach(), if(), FindMyStructure(), for()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell(), PBSActiveObjectAction(), FeedWithItems(), GetDebugInfo(), ToDictionary()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), AcceptVisitor(), OnError(), OnAction(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, CharacterCheckNick(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), catch()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): IState.cs, IState, Perpetuum.StateMachines, _onExit(), _onUpdate(), Create(), _onEnter()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), HandleRequest(), using(), ProductionRemoveFacility(), Perpetuum.RequestHandlers.Production

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, foreach(), using(), MissionFlush()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), ForceDockAdmin(), ForceDock, Perpetuum.RequestHandlers, HandleRequest()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), if(), Perpetuum.Accounting.Characters, ToCharacter(), GetCharacterIDs()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), Perpetuum.Threading, AnonymousDisposable(), Dispose(), Create()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneSetLayerWithBitMap()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), SparkTeleportDelete()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), Perpetuum.Services.Looting, GetIntrusionLootInfos(), GetNpcLootInfos(), ILootService

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), OnReloadClick(), InitializeComponent(), PresenceFlocksWindow()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), DoHarvesting(), if(), CreateBeam(), catch(), Perpetuum.Modules

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, foreach(), CorporationDocumentOpen, HandleRequest(), if()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AddProperty(), Perpetuum.Modules, UpdateProperty(), ArmorRepairerBaseModule(), ArmorRepairModule(), AcceptVisitor()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels, CategoryFlagsPickerViewModel()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, foreach(), CharacterGetProfiles(), HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, HandleRequest(), ZoneForceDeconstruct, using(), if(), Perpetuum.RequestHandlers.Zone

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, if(), TrainingArtifactLootGenerator(), ArtifactLootItems()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions(), IEnvironmentHandler, SampleEnvironment()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Two_flags_on_one_account_with_no_session_are_both_counted(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), The_census_takes_a_reading_as_soon_as_it_starts(), Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), Perpetuum.Tests.Unit

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), DistanceConstants, foreach(), if()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), BaseListFacilities(), switch()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetCommon(), ISparkTeleportRepository, GetAllByCharacter(), GetAllByDockingBase()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), foreach(), ZoneDrawBlockingByDefinition()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), using(), ZoneSetReinforceCounter, if(), Perpetuum.RequestHandlers.Zone

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateIntIDGenerator(), CreateLongIDGenerator(), LongIDGenerator(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Perpetuum.Items, PerpetuumException(), RespecToken, Activate()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), Equals(), AcceptVisitor(), TerrainLock(), Perpetuum.Zones.Locking.Locks

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), AddInfoToDictionary(), ITechTreeService, GetUnlockedNodes()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, Perpetuum.Zones, for(), CylinderIntersection(), GetAltitude(), LOSResult, LineOfSight()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToAggressorAI(), UpdateHostile(), Update(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Exit()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), Perpetuum.EntityFramework, if(), DefinitionConfig()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailOpen, using()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Enter(), Update(), ToEscortIndustrialDroneAI()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), catch(), SetDecor(), return(), if()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, OnOrderTypeFilterChanged(), if(), foreach(), ApplyFilter(), CanRefresh()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), CheckResult(), GetRandomPos(), FindClosestWalkable()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), Perpetuum.Zones.Artifacts, IArtifactLoot, ArtifactLoot()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), for(), SlopeLayer(), CheckSlope(), UpdateSlopeByArea()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, if(), Build()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, catch(), LogExceptions(), Perpetuum, if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), foreach(), ProcessManager(), if(), StopProcess()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Visit(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), Update()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, RandomFlockReader, Init(), GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest(), using()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneInfo(), GetZoneConfigDictionary()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), _formater(), DelegateLogEventFormatter()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), ScanItems(), ItemScannerModule(), HandleOffensivePVPCheck(), Perpetuum.Zones.Scanning.Modules

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Scanner()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate(), AcceptVisitor()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), IContainerAccessChecker, Perpetuum.Containers, CheckDockedState(), switch()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), using(), MissionAbort(), Perpetuum.RequestHandlers.Missions

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, _logger(), Log(), DelegateLogger()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentDelete

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): Observer.cs, Observer, OnError(), Perpetuum.Reactive, Dispose(), Subscribe()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, IArtifactRepository, DeleteArtifact()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerAreaUpdated(), INotifyLayerUpdated, LayerUpdated(), Perpetuum.Zones.Terrains

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, SendStateToClient()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit, AddProperty()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Create(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData, CommandArgs()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, CachedRobotTemplateReader(), RobotTemplatesModule

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), GetOptionsByRequest(), GetFinishedAndLastMissions()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionResolveTest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), AddToDictionary(), Init(), Perpetuum.Zones.PBS.ProductionNodes, OnSave()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), if(), PriceCalculator(), ItemPriceHelper(), Visit()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), HandleRequest(), ExtensionFreeAllLockedEpByCommand(), Perpetuum.RequestHandlers.Extensions

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), OnAction(), CreateBeam(), Perpetuum.Modules.Terraforming, using()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), CalculateValue(), TryGetMiningAmmoModifier(), Perpetuum.Modules, ApplyMiningAmountModifier()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MassMailOpen

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailUsedFolders, if()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, OnSummonSuccess(), Initialize(), Perpetuum.Zones.NpcSystem, NpcEgg

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), foreach(), CreatePresence(), AddPresence(), if()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), Query(), Perpetuum.Collections.Spatial, while(), foreach()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), ZoneUploadScanResult(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Enter(), Update()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Exit(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, GetStanding(), GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), while(), new(), if(), AutoMarketRepository()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), WriteHexInteger(), if(), for(), WriteChar()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), AddProperty(), ApplyFieldEffect(), if(), GetTargetsByPosition()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), NpcMessage(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, Perpetuum.Zones, GetPlayer(), IZoneManager, TryGetPlayer()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, if(), GetLootItems(), foreach(), IsInAssignment(), PrintDebug()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), if(), ParseAdminCommand(), TryInvokeCommand(), WriteLogToDb()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), OnAmountChanged(), OnCreateBuybackOrdersChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, Perpetuum.Groups.Corporations, ToDictionary(), ToString()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), Perpetuum.RequestHandlers.Zone, UseItemVisitor(), Visit()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), Get(), Perpetuum.Services.ExtensionService, ICharacterExtensions

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge(), using()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadAllSetsAsync(), LoadThresholdsAsync()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, WreckBeamBuilder(), GetWreckBeamType(), Perpetuum.Units, Build()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, if(), PBSFeedableInfo, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Perpetuum.Wallets, OnCommited(), ToString(), Wallet(), GetBalance()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, WeatherEventListener(), _onNext(), WeatherMonitor()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), GetRandomPosition(), GetCenter(), Ground(), Perpetuum

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), ToString()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), ToString(), PlantRule(), GetBlockingHeight(), CheckConsistency()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationHangarFolderSectionCreate()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), using(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, if(), Create(), Perpetuum.EntityFramework, EntityFactory()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), IRequestHandler, Perpetuum.Host.Requests, HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), ISeasonService, Perpetuum.Services.Seasons, RecordActivity()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, FindSpawnPosition(), PveRiftSpawnPositionFinder(), SpawnRift(), RiftManager(), PvpRiftSpawnPositionFinder()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), Reprocessor(), ReprocessQuery(), RealMaxSlotsPerCharacter(), if()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, AcceptVisitor(), if()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), ArtifactScannerAmmo()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), ToDetailedDictionary(), Perpetuum.Services.Mail, MassMail

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, CompositeArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, AddReader()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), Convert(), _converter(), Perpetuum.Converters

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Perpetuum.Items, GetByDefinition(), Init()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, Translate(), CanRefresh(), AutoMarketStatisticsViewModel(), RefreshAsync()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), IPropertyModifierCollection, GetPropertyModifier(), Perpetuum.Items

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), Perpetuum.Log.Loggers, Log(), CompositeLogger()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, PerpetuumException(), if(), LoadItemOrThrow(), LoadItem()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), CharacterIsOnline(), Perpetuum.RequestHandlers.Characters, if()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Clear(), Perpetuum.Tests.Fakes, Log()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), ToDictionary(), ToString(), Perpetuum.Zones.Intrusion

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Perpetuum.Zones.Movements, Start()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CheckGlobalLimit(), Perpetuum.Services.ItemShop, RemoveFromContainer(), ToDictionary(), CreateTargetItem()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, MineralLayerVisitor, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), LayerVisitor

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): ServerWideEpBonusRepository.cs, Save(), ServerWideEpBonusState(), GetForUpdate(), Get(), Perpetuum.Services.EventServices

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, IN(), for(), LoadCloneExtendedAsync(), LoadAsync()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, IAltitudeLayer, return(), Perpetuum.Zones.Terrains, GetValue(), GetAltitude()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), Perpetuum.Services, DoRefresh(), ArtifactRefresher

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), foreach(), Perpetuum.Robots, if()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CreateDeployableItem(), CanDeploy(), PerpetuumException(), if(), Perpetuum.Deployers

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), Perpetuum.Deployers, CanDeploy(), if()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), ToEnumerable(), Perpetuum.Data, while()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), GetEnumerator(), Contains(), Perpetuum.Collections

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, using()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateList()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), Perpetuum.Zones.Training.Reward, TrainingRewardRepository()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadAutoMarketRowsAsync(), LoadCategoryRowsAsync(), var()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, using()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), RobotTemplateBuild()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), Perpetuum, FromLength(), GetHashCode(), return()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneSampleEnvironment

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, Perpetuum.RequestHandlers.Zone.PBS, foreach(), PBSGetTerritories, GenerateTerritoryDictionary(), HandleRequest()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects, if()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), FindNextRoamingPosition(), IRoamingPathFinder

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), Perpetuum.RequestHandlers.Mails, MailMoveToFolder, HandleRequest()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, switch()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), Modify(), switch(), if(), Create()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), AddWeight(), if(), GetHashCode(), WriteLog()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Grid, CalculateGridSize(), Perpetuum.Collections.Spatial

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), Dock

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), using(), AddNews, Perpetuum.RequestHandlers

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, BaseSelect, HandleRequest(), using()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), HandleRequest(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, CorporationTransfer, using(), HandleRequest()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetColor

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), foreach(), HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, HandleRequest(), if()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), RefreshThreat(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), MissionStartFromZone()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, catch(), OnPropertyChanged(), TryAdd(), if(), foreach()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), Perpetuum.Modules.EffectModules, AcceptVisitor(), OnStateChanged(), CanApplyEffect()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), foreach(), Perpetuum, DateTimeOffset(), Clear()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Build(), ErrorPacketBuilder(), Packet()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, FlockSummary, FlockLoad, LoadAllAsync()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), ChangeState(), FiniteStateMachine, Perpetuum.StateMachines

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), HandleRequest(), TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, if(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), MarketAveragePriceEntry()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, while(), Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository(), LoadAllAsync()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), SetID(), WithDefinition(), With(), Build()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), RecalculatePricesAndRenewOrders(), catch(), if(), Init()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Perpetuum.Tests.Fakes.Sessions, GetBySteamId(), Update(), Insert(), FakeAccountRepository()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter(), Init(), ProductionDecalibration(), ProductionComponent()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSampleDecorEnvironment

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionRandomPoints()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), FieldEccmEffectGenerator(), AddProperty(), ApplyFieldEffect(), GetTargetsByPosition()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, ConvertBack(), Perpetuum.AdminTool.Common, Convert()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), StandingList(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate, HandleRequest(), using()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, if(), Perpetuum.RequestHandlers.Zone

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, RobotEmpty

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), Perpetuum.Services.Social, FriendInfo(), ToString()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), AcceptVisitor(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), Kill(), EjectCargo(), IsHostile(), IndustrialTurret()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, ExtensionTest(), using(), HandleRequest()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Validate(), ToDictionary(), Create(), Build()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, GetCredit(), ICharacterCreditService, SetCredit()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), HandleRequest(), PBSGetReimburseInfo

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), Ping

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, foreach(), CharacterNickHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), ItemCountOnZone()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), Perpetuum.Zones.Blobs, UpdateBlob(), IBlobHandler

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), GetInfos(), Perpetuum.Services.Looting, NullLootGenerator

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), Perpetuum.Zones.Terrains, if(), for()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Perpetuum.Tests.Infrastructure, lock(), Install(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), HandleRequest(), PickRandom(), ZoneFillGroundTypeRandom

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneNpcFlockDelete()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine(), HandleRequest(), using()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCleanUp()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), for(), Layer(), OnAreaUpdated(), OnUpdating()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), GetHashCode(), if(), int(), Perpetuum.Services.Sessions

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), UnlockedSpark(), Perpetuum.Services.Sparks, if()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, Account, ForceConfirmEmail(), ToDictionary()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Update(), Perpetuum.Zones.PBS, if()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, Factory(), HandleCorporationCommand(), GetOrAddCorporation(), switch()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, GetRifts, if(), HandleRequest()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), switch(), ZoneClearLayer, Perpetuum.RequestHandlers.Zone

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), ProductionLineCalibrate(), using(), Perpetuum.RequestHandlers.Production

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, Perpetuum.AdminTool.Settings, if(), ConnectionSettings, BuildConnectionString()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), GetRandomPos(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), Perpetuum.RequestHandlers.Missions, using(), HandleRequest()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), foreach(), Perpetuum, if()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos(), ITechTreeInfoService

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), SendSafeSpawnPoints()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, CharacterSetAvatar

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), MaterialInfo, ItemInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks, foreach()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, if()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, if(), Perpetuum.Services.Social, GetCharacterSocial()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, GangModule(), AddProperty(), Perpetuum.Modules, SetupEffect()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), CorporationHangarSetName, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMyStandings(), if()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), INpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, GlobalTimer(), Perpetuum.Timers, if(), IsPassed()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), JumpAnywhere()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Perpetuum.Items, CalibrationCapsuleRecord(), Activate()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), InverseBoolConverter, Convert()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, GenerateArtifacts(), MissionArtifactGenerator(), if(), Perpetuum.Zones.Artifacts.Generators

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers, using()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), foreach(), CorporationCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI, ToActiveAI(), Enter()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), SendToAll(), SendToOne(), GetMember(), Channel()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), ToString(), ToDictionary(), Perpetuum.Items, randomQuantity()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, ITeleportStrategyFactories

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RequestInfiniteBox

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSearch

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDelete, using()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), if(), lock(), RestoreFromDatabase(), PublishCommittedState()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), foreach(), if(), return(), HasAccess()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), CreateFromDictionary(), Perpetuum.Items.Templates, OnBuild(), OnValidate()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), BaseGetInfo(), if(), Perpetuum.RequestHandlers

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), AcceptVisitor(), Perpetuum.Containers, LimitedBoxContainer

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), if(), GetNames(), ToEnumerable(), return()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, LootInfo(), Gift(), Open()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), RemoveMissionStructure, using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionCancel()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), Perpetuum.RequestHandlers.Production, ProductionLineDelete(), HandleRequest()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility(), OnPBSStopFacility(), catch(), using()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), EnergyStateFactory(), ActiveEnergyState(), WarmUpenergyState(), PBSFacilityUpgradeNode()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, OnStartup(), if(), Shutdown()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentDeliver

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, using(), ProductionResearch(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), AddLogEntry(), ContainerLogger(), WriteLog(), if()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), lock(), if(), DamageProcessor(), OnRequipUnit()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), GetCharacterDefaultExtensions(), ExtensionReader(), GetEnablerExtensions(), if()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), catch(), PlayerMoveCheckQueue(), Dispose(), PlayerMoveChecker()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, CalculateValue(), foreach(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, Deploy(), CheckBlockingAndThrow(), GateDeployer()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, CorporationHangarLogClear, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), HandleRequest(), CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), HandleRequest(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), GetAll(), Perpetuum.Items.Templates, Init()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), MassMailSend, using(), Perpetuum.RequestHandlers.Mails

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), foreach(), Perpetuum.RequestHandlers, HandleRequest(), StackTo

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), switch()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterTransferCredit

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Perpetuum.Containers.SystemContainers, DefaultSystemContainer, Create(), return()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting, Get(), GetAll()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, foreach(), Build(), UnitPropertiesUpdatePacketBuilder()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, RebuildSlots(), foreach(), PopulatePicks(), if(), LoadFromGenxy()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnCloseClick(), ExportScriptWindow()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, ProductionReprocess(), using(), HandleRequest()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG, HandleRequest()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), using(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), Perpetuum.RequestHandlers.Channels, if(), HandleRequest()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader, GetAll(), Get()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangInfo()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Exception_is_recorded_as_an_exception_event(), Perpetuum.Tests.Unit, Info_is_recorded(), RecordingLoggerTests()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), PollGet, if(), Perpetuum.RequestHandlers

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), GetIntrusionSiteInfo, if(), Perpetuum.RequestHandlers.Intrusion

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, LoggersModule, LoggerCache(), ChannelLogger(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, using(), ChannelCreate(), HandleRequest()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts(), Artifact()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), while()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, if(), CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), if(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), GetThis()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), InterzonePresence(), InterzoneRoamingPresence(), OnFlockRemoved(), if()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationRename()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), ZoneSOS()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), return(), if(), WallHealerDeployer(), DecreaseMedicineAmount()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), return(), ValidateMessage(), TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, IsPassable(), Generate(), Build(), while(), Perpetuum.Zones.Terrains

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Update(), Perpetuum.Robots.Fitting, Insert(), Delete()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), GangInviteService(), Start(), if(), AddInvite()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, foreach(), Update()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList(), HandleRequest(), LoadExtensionCategories()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), if(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DrillerModule(), CheckEnablerEffect(), DoExtractMinerals(), foreach()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, if(), ProductionHistory

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), GetWinnerCorporationEid(), if(), OnDead(), AppendTopScoresToPacket()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), UpdateNews

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), GetHashCode(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage(), HandleMessage(), TryGetWeatherMessage()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SignOut

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ToDictionary(), ExtensionInfo(), Perpetuum.Services.ExtensionService

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), if(), UpdateControlInfoWithinRange(), for(), using()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetEffect

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, MassMailDelete, using(), HandleRequest()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), if(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, Update(), FillModuleActivators(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), HandleRequest(), TradeRetractOffer(), Perpetuum.RequestHandlers.Trades

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), if()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, OnUpdate(), PBSActiveObject(), LazyInitCycleTime(), Perpetuum.Zones.PBS, PBSActiveObjectAction()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic, using()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if(), GetIntrusionMySitesLog

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTargetProduction(), Visit_MissionTarget(), Visit_MissionStructureTarget()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), RegisteredPlayer(), foreach(), AlarmSwitch(), if()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), RedeemableItemActivate(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), HandleRequest(), if()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, SelectActiveRobot()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), Enter(), ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), GetMarketState(), MarketStateRequestHandler()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, HandleRequest(), ZoneKillNPlants, if(), Perpetuum.RequestHandlers.Zone

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), CreateFromRecord(), if(), NotImplementedException(), PerpetuumException()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), Destination(), CustomRiftConfig(), if(), GetById()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree, GetNodes()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, FindContainer(), foreach(), FindContainerOrThrow(), ZoneExtensions

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), SaveToDb(), return(), if(), foreach()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionSpotPlace

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetNote, if()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ServerWideEpBonusState.cs, ServerWideEpBonusState.cs, IsActive(), Perpetuum.Services.EventServices, GetRemaining(), ServerWideEpBonusState()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), Update(), if(), Perpetuum.Services.Relay

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLootItems(), if(), RelicLoot(), RelicLootGenerator()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), MaterialHelper(), LoadMaterials(), Perpetuum.Zones.Terrains.Materials

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), IBeamService, Perpetuum.Zones.Beams, Clear()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Health_ClampedToByteRange(), PlantRuleTests, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), Perpetuum.Tests.Unit

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, HandleRequest(), TransferData(), if()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketTaxChange, using()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), InactiveAI(), ToInactiveAI()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Artifact(), ToDictionary(), Perpetuum.Zones.Artifacts

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), CharacterList(), Perpetuum.RequestHandlers.Characters, foreach()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, AcceptVisitor(), GetTeleportDescriptions(), Activate()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AcceptVisitor(), AddProperty(), OnError(), Perpetuum.Modules, OnAction()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, LoadAllAsync(), NpcLootRepository(), while(), Perpetuum.AdminTool.Loot

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), TrackedMail, Perpetuum.Services.Mail, toDictionary()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, HandleRequest(), for(), ZoneCopyGroundType()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems(), Perpetuum.RequestHandlers

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), switch(), GenxyException(), PerpetuumException(), CanUse()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), GenerateDeliveryHelpers(), DeliverSingleMission(), DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Unpack(), Perpetuum.Items, ItemUnpacker, Visit()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, ITaggable, GetTagger(), Tag()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Perpetuum.Services.ExtensionService, WasExtensionPointsCheckToday(), GiveExtensionPointsService, Update(), DoGiveExtensionPointsToAccounts()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SetRobotTint

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultUploadFromItem

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, PathFindService(), lock(), while(), if(), catch()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), return(), foreach()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), UseItem(), TrainingKillSwitch, Perpetuum.Zones.Training

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), OnFilterTextChanged(), AddSetMemberViewModel()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), Perpetuum.Builders, Build(), AnonymousBuilder()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, DetectionModule(), AddProperty(), SetupEffect()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), EnableSelfTeleport()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteStart, using()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, GetCredit(), SetCredit(), CharacterCreditService

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), foreach(), CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, ForceStanding(), HandleRequest()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, if(), catch(), Stop(), Start(), Perpetuum.Threading.Process

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Builder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetOrThrow(), Perpetuum.Containers, Container, GetContainersWithItems(), return()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketInsertStats

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteDelete

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUpdateBody

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), foreach(), LookUpContainerForMissionDeliverItems(), if()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), DrawRamp(), for(), foreach()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), AttackCombatDroneAI(), if(), WriteLog()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), LiquidLayer()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, Set(), SetWithAbsoluteExpiration(), if(), return()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, Perpetuum.Services.PathFind, EnqueuePathFinding(), IPathFindService

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), Perpetuum.Log.Formatters, switch(), DefaultLogEventFormatter

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, PathFindInfo(), HomePathFindInfo()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, if(), while()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), SocialFriendRequest, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), if(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, The_cache_reload_runs_outside_any_transaction(), Both_statements_run_and_in_order(), The_recalculation_runs_inside_a_transaction()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), CompareTo(), AddIndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), ToInactiveAI(), Exit(), AttackHostile()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, HandleRequest(), GetCommands

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), AnonymousState(), Exit(), Enter()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Contains(), Diagonal(), Position()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), OnPropertyChanging(), Perpetuum.EntityFramework, if()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, AllianceDescription, ToDictionary()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), LongIDGenerator, Perpetuum.IDGenerators

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, HighScore(), Perpetuum.Services.HighScores, ToDictionary()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, MarketSetState(), HandleRequest()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, GetMyHighScores(), HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, ChannelBan(), HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), PerpetuumException()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, GetHashCode(), if(), return()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), DoSummon(), if(), PBSEgg()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), TransferCredit(), foreach(), if()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Dispose(), Perpetuum.Tests.Infrastructure

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), IsCommandBotPrimaryLock(), CombatDrone(), if()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), IRobotTemplateRepository, Perpetuum.Items.Templates

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, GetEnumerator(), Remove(), LazyDictionary(), Add()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), if(), foreach(), DrawEntriesOnBitmap()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Contains(), Get(), Perpetuum.Tests.Fakes.Sessions, Add()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, Delete(), GetAll(), GetAccessLevel(), Get()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), FleeAI(), if(), StartRetreatPath()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), CharacterDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, ProductionResearchQuery(), HandleRequest()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), OnGathererMaterial(), foreach()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), EffectModule(), OnApplyingEffect(), if()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), ProductionDataAccess(), if(), GetDecalibration()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Factory(), if(), Perpetuum.Services.ProductionEngine, Collect()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, GetRandom(), Add(), Perpetuum.Collections, WeightedCollection

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), if(), EndMassProduction(), foreach()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetItem(), SetCorporation(), SetContainer()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, ISparkExtensionsReader

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), EconomyMoneySupplyViewModel(), CanRefresh()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), if(), using(), NewItemRepository()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor, HandleRequest()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionForceEnd()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnDispose(), OnCompleted(), Create(), OnNext()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition(), Init(), GetThresholds()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, CreateHighScoreFromRecord(), if(), SendHighScoreToPlayer(), HighScore()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Roll(), Perpetuum.Services.Looting

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Update(), Factory(), Perpetuum.Zones.Terrains

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), Perpetuum.Zones.Beams, BeamPacketBuilder()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), Effect(), OnRemoved(), if()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), GetCapacityInfo(), IsEnoughCapacity(), ToDictionary()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, MineralScanResultList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountList()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), Perpetuum.Zones.Effects, NoxEffect

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), EntityEnvironmentDescription(), LoadEnvironmentSql(), Perpetuum.Zones.Environments

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), CollectEnvironmentFromPosition(), if(), ZoneEnvironmentHandler()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, OnBuild(), Create(), OnValidate()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, if(), ItemTemplate(), OnBuild(), OnValidate()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Combine(), Perpetuum.Items.Extensions

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo(), if()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkList()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), if(), foreach(), GetZone()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole(), HandleRequest()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), Perpetuum.Groups.Gangs, if()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), VolunteerCEOService(), SendVolunteerStatusToMembers(), GetExpiredVolunteers()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationTransactionHistory

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach(), using()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints(), UpdatePoints()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, Points(), ToDictionary()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), TechTreeGroupInfo, Perpetuum.Services.TechTree

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), Perpetuum.Items.Templates, if(), foreach()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), RawSqlChange(), Perpetuum.AdminTool.Editing

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), Perpetuum.Zones.PBS, TransferToConnections(), ICorePumpHandler

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, CorporationNameHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), GetEnumerator(), NotOfTypeHolder(), if()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, GetResearchLevels()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), if(), foreach()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SendProgressToPlayer(), SpecimenProcessingSAP(), if()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), ZoneGetBuildings, Perpetuum.RequestHandlers.Zone

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, IUsableItem, UseItem()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage, HandleRequest()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultCorporations()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), Perpetuum.AdminTool.Entities, while(), if()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay, if()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), foreach(), MiningLogHandler(), if()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), foreach(), ItemSupply()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, NewsCategory(), HandleRequest()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, HandleRequest(), Perpetuum.RequestHandlers, MtProductPriceList()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, ToString(), SpawnPortalMessage()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnRepair(), switch(), OnAction(), if()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), if(), ProcessCreditQueue(), ProcessCreditPayments()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, IFittingPresetRepository, DeleteById()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), Get(), GetAll(), DeleteById()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Perpetuum.Builders, Build()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): Creature.cs, OnUnitTileChanged(), SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketItemList()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, CreateInstanceCore(), Perpetuum.AdminTool.Common

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), ConnectionActivity(), Perpetuum.Network, IsSilentForLongerThan()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Update(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks, ToString()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfo, HandleRequest()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), ChannelListAll(), Perpetuum.RequestHandlers.Channels

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), Perpetuum, if()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Perpetuum.Services.Sessions, Contains(), Get()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, catch()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), TryGetPlayer(), if()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate(), IMineralNodeGenerator

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, return(), BuildConstructionAmmoLoot(), GetByLevel(), if()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), OnPropertyChanged(), TotalOut(), OnIsLoadingChanged()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach(), GetNonPersistentArtifactIds()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterList

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), BuildPacket(), Perpetuum.Zones.Locking, VisitUnitLock()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), OnProcessReceivedRawData(), Perpetuum.Network, OnProcessOutputPacketData()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect(), AcceptVisitor()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, Perpetuum.Services.Sessions, if(), ClearForAccount()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Activate(), Perpetuum.Items

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), if(), foreach(), GetCalibrationDefault()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerMessage

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, Perpetuum.Host.Requests, ZoneRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), Perpetuum, IArgument

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, Perpetuum.RequestHandlers, ServerShutDown(), HandleRequest()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), GetSpawnPosition(), IsPresenceInSpawningState()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), Perpetuum.Zones.NpcSystem, if()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, Perpetuum.Modules.RemoteControl, SetupEffect(), CreateAndConfigureRcu(), if()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), foreach(), catch(), if()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), foreach(), GetGangMembersByGangId(), Perpetuum.Zones

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), Perpetuum.RequestHandlers, SignIn()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationLogHistory, HandleRequest()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery(), HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate(), BlobEmitterUnit

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), IRandomFlockSelector

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), ToString(), Perpetuum.Collections.Spatial

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), for(), Perpetuum

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), Perpetuum.AdminTool.Views, OnAddItemClick()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), return(), Node(), NormalRoamingPathFinder()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), GetEffects(), Perpetuum.RequestHandlers

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), if(), FreeRoamingPathFinder(), catch()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, HandleRequest(), Perpetuum.RequestHandlers

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, CharacterSetCredit, HandleRequest()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), Perpetuum.Zones.PBS, ConsumeAmmo(), OnAction()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), getWeatherState(), Perpetuum.Services.Weather, CreateUpdatePacket()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ToDictionary(), Perpetuum.Services.Trading, GetTradeInfo(), ItemTradeInfoBuilder

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), PerpetuumException()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, Load(), SeasonModule

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), Perpetuum.Modules, AddProperty(), AcceptVisitor()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), IProductionDataAccess, Perpetuum.Services.ProductionEngine

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateIsland

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxLogList

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListRunning()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), Perpetuum, if()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), GetUnitInfo(), Perpetuum.Zones.CombatLogs

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Convert(), Perpetuum.Converters, IConverter

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), CleanExpiredThreats(), foreach(), PseudoThreatManager()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneDebugLOS

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, AlarmStart, HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), foreach(), using()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, foreach(), Create(), Build()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, if(), MailEventReport(), SendMail(), SendWelcomeMail()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), if(), foreach(), catch()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailList

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, OnPropertyChanged(), TryAdd(), catch(), if()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, ContainerAccessChecker(), CheckAccess(), Visit(), if()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetMaterialLayer(), Terrain, Perpetuum.Zones.Terrains, GetLayerByType()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter(), HandleRequest()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), Perpetuum.Units, UnitUpdatePacketBuilder()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeList()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateBeam(), CreateDebugBeam(), if(), CreateBeams()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ToString(), ProductionRefreshInfo

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, RechargeCore(), Perpetuum.Units

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), foreach(), Get(), Perpetuum.Services.Sparks

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, ChannelTypesModule, Load()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), ChangeApplier(), Perpetuum.AdminTool.Editing

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, TriggerMissionStructure, HandleRequest()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent, HandleRequest()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), CharacterProfile, Perpetuum.Accounting.Characters

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), Perpetuum.Zones.Intrusion, SAPInfo()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, if(), Update(), Reset()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityInfo()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MissionsModule

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), SendUpdateToOwner(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Dispose(), BufferedLogger(), Log()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase, HandleRequest()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Perpetuum.Log.Loggers, Log()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, IUnitVisibility, GetLineOfSight()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), PerpetuumException()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), RobotTemplateRelationData(), LoadChassisBonusesAsync(), Perpetuum.AdminTool.NewRobot

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), GetProbability(), if(), OnAction()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeCancel()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, GetOrThrow(), Build(), Perpetuum.Robots, Robot

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart(), HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), foreach(), NotifyClient(), if()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), GetName(), Perpetuum.Zones.Terrains.Materials

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), LoadAccount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Update(), foreach(), Perpetuum.Zones.Movements

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, DistortionMultiplier(), ProductionDecalibration()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, TestOne(), catch(), for()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), RemoteControlledDroneBehavior(), Behavior(), NeutralBehavior()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), Perpetuum.Services.Sessions, DeselectCharacter()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), _onRollback(), _onCompleted(), Create()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, OnPropertyChanging(), CalculateValue()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, NullArtifactGenerator

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), foreach(), Perpetuum.Zones

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), if(), using(), return()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), GetAll(), VolunteerCEORepository(), PerpetuumException()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneListPresences

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters, foreach()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLineQuery()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), SaveMineralNode()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), Perpetuum.Zones.Terrains, for(), if()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, return(), catch()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, Perpetuum.Services.Relay, EnqueueAccount()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), foreach(), HarvestLogHandler(), WriteHarvestLogToSql()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo(), return()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), Perpetuum.Data, catch(), if()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxTargetingRangeProperty()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, ILayerAction, Execute(), Perpetuum.Zones.Terrains

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), MarketListFacilities(), Perpetuum.RequestHandlers.Markets

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): Turret.cs, IsHostile(), Turret(), LockHostile(), if()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, HandleRequest(), DecorCategoryList

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListApplications

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, Perpetuum.Modules, if(), CreateAndConfigureRcu(), SetupEffect()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, GetNextPresence(), NotImplementedException(), NpcReinforcements(), for()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Init(), Perpetuum.Modules, if()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), Perpetuum.Services.Social, ISocialService

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, foreach(), if()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionPublicLog

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), MissileWeaponModule(), AddProperty(), if()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), Perpetuum.Modules, if(), SetupEffect()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), GetWithItems(), GetFromStructure(), ContainerHelper()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), ILoggerCache, Perpetuum

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, IDiscordPinStateRepository, Upsert()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), GetNextID(), Perpetuum.IDGenerators

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, IIDGenerator, GetNextID()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, CorporationAlias(), ToDictionary()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), ToDictionary(), GetAllByCorporation(), ConvertTo()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), SetupEffect(), Perpetuum.Modules

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, ProxyBuilder(), Build()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), ToInsertString(), Perpetuum, Remove()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, Format(), ILogEventFormatter

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, GetCurrentDayTime(), Perpetuum.Services.Daytime, IGameTimeService

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed, HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), if(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, StandingLogEntry, ToDictionary()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, GetDictionary(), catch()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, foreach(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, switch()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, using(), foreach(), HandleRequest()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), CloneExtendedData, Perpetuum.AdminTool.NewItem

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath, HandleRequest()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), ToHomeAI(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), if(), GenxyString()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateICSCoin(), CreateUniversalCoin()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), OnThreatUpdated(), Hostile()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), foreach(), if()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), GameTimeService(), RefreshCurrentDayTime()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), DynamicCalibrationProgram(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), if(), ToString()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneFixPBS

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), if(), HybridRobotBuilder()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), SetupEffect(), ApplyEffectToTargets()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), CreateDeployableItem(), Perpetuum.Zones.Teleporting

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ServerWideEpBonusRepository.cs, ClearExpired(), if(), Read()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), MobileStrongholdTeleport(), CheckDeploymentAndThrow()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), if(), TrySetPrimaryLock()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects, if()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), ProcessDecorator(), Update()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), Equals(), TimeRange()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), IsPassed(), ShiftedConsumerTimer()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), SessionID(), Equals()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), CorporationData(), Select()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), if(), OnPickAttributeClick()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), if(), PickCalibrationAttribute_Click()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), foreach(), for()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), Enter()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), foreach(), ReprocessSessionMember()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), Visit(), ProductionComponentCollector()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), ProductionDescription(), foreach()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), DateTimeRange(), Equals()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), Enlist(), InDoubt()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), CellCoord(), if()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), ChassisBonusRow(), NewRobotRepository()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), if(), UpdateStatus()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), CorporationHandler(), ArgumentOutOfRangeException()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), IntRange(), Equals()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), RepathToTarget(), if()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), ToAggressorAI()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), WriteLog(), EscortCombatDroneAI()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), OnIndustrialValueUpdated(), if()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), if(), CharacterSelect()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), if(), ItemPropertyModifier()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), PerpetuumException(), CharacterCreate()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): SocketExtensions.cs, if(), catch(), Perpetuum.Network

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), HarvestingAmountModifierProperty(), if()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), if(), Perpetuum.Modules.ModuleProperties

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), AcceptVisitor(), Perpetuum.Modules

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), if(), AddProperty()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), DynamicProperty(), OnPropertyChanged()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), GetTargetsByPosition(), OnEffectRemoved()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, IsHostile(), SentryTurret(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), for(), if()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), AddItemTradeInfo(), TradeItem()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), if(), OnDebugLOS()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), OnChanged(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), Perpetuum.Zones.RemoteControl, AcceptVisitor()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetByAccountTransactionType(), GetProductInfos()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), if(), SendPacketToGang()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, if(), PickAttributeLeg_Click(), PickAttributeInventory_Click()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), LogTransaction(), Deploy()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), RebuildAmmoPicks(), foreach()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), using(), PerpetuumException()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Perpetuum.Comparers, Equals()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), OnError(), WebberModule()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), CharacterSocial(), if()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, using()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), OnStateChange(), if()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, CoreRecharger, Perpetuum.Units

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, Decompress(), fixed()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Equals(), Perpetuum.Zones.RemoteControl

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), WriteEnvironmentToSql(), ConvertFromString()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), IntervalLayerSaver(), if()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitLayer(), VisitOreLayer()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, SilentFor(), while(), if()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), InitStateMachine(), ResetDynamicDespawnTimer()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), WallBuilderModule(), ForceGrowWall()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), MobileWorldTeleport(), if()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), if(), SetAmmo()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), OnFlushing(), Flush()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), Create(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), if(), PackageItemPickItem()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), CheckForBrokenLinks(), RandomMission()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, TryLoad(), catch()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), foreach(), catch()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Dispose(), Perpetuum.Items

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), AddProperty(), ConfirmRetreat()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), if(), ScorcherModule()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), while(), for()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), if(), QuadTree()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), OnPropertyChanged(), if()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), if(), RobotComponentTemplate()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), RefreshDerivedAsync(), if()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), if(), catch()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), if(), foreach()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, Perpetuum.EntityFramework, IEntityServices

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), new(), EXISTS()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, QueueSave(), OnPropertyChanged(), if()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): SocketExtensions.cs, SetKeepAlive(), checked()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, Perpetuum.Host.Requests, RequestHandlerFactory.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessLevel.cs, AccessLevel.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, AddProperty(), EngineeringRemoteControllerModule()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), AddProperty()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, AddProperty(), HunterRemoteControllerModule()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): TierType.cs, Perpetuum.ExportedTypes, TierType.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, Perpetuum.Services.Channels, PresetChannelRoles.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, if(), SentryTurretRetreatAI()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2673 - "File (Community 2673)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2731 - "File (Community 2731)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

