# Graph Report - src  (2026-10-03)

## Summary
- 20730 nodes · 35015 edges · 2736 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `UnstackAmount` - 3 edges
3. `ListContainer` - 3 edges
4. `SetItemName` - 3 edges
5. `LootItemRepository` - 3 edges
6. `TrashItems` - 3 edges
7. `SeasonRepository` - 3 edges
8. `ILootItemRepository` - 3 edges
9. `RelocateItems` - 3 edges
10. `Perpetuum.Groups.Corporations` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, TestMissions(), SpawnRelic(), RenameCorp(), RemoveFromChannel(), RelayOpen(), RelayClosed(), cmd() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, ApplyEffect(), AddProperty(), AddToZone(), Perpetuum.Units, OnUpdate(), OnUpdated() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteSuccessLogAllTargets(), WriteAllTargetsToSql(), while(), ToString(), TryAdvanceTargetGroup(), SetIssuerCorporationAndAllianceByConfigMission(), SendZoneNewMission() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), CheckNickAndThrowIfFailed(), CompareTo(), CleanGameRelatedData(), Exists(), CreateCacheKey() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, CalculateTokensDrop(), CamouflageBonus(), ApplyInvulnerableEffect(), AcceptVisitor(), ClearStrongholdDespawn(), CheckPvp(), CheckDockingConditionsAndThrow() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, LookupPrimaryDefinitionOrSetFromPools(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), if(), HarvestPlantRandomTarget(), foreach() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, Perpetuum.Groups.Corporations, OnMemberRoleUpdated(), OnMemberRemoved(), WriteValueToDb(), WriteRoleHistory(), WriteRenameHistory() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, SendPacketToLooters(), SendLootListToPlayer(), SendLootListToLooters(), ResetOwner(), RemoveFromZone() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, catch(), CanHandleMissionEvent(), AlarmSwitchZoneTarget(), ToDictionary(), SwitchEventInfo(), SummonEggEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), return(), ReadValueAsString(), ReadPoint(), ReadLong(), ReadLongArray() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, PackageGenerateAll(), LogTransaction(), NotImplementedException(), GetExperienceBoostingFactor(), GetEpForActivityHistory(), GetDeletedCharacters() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, OnNext(), OnDisconnected(), OnDispose(), switch(), Start(), Stop(), HandleReleaseLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, UseItemsupplyMissionTarget(), TeleportMissionTarget(), switch(), SubmitItemRandomTarget(), SummonNpcEggMissionTarget(), ReachPositionMissionTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetIntrusionStabilityPublicLog(), GetIntrusionStabilityLog(), GetOwnershipInfo(), GetOwnerRefundMultiplier(), GetFacilityPointsSpent(), GetEffectBonusStabilityThreshold(), GetFacilityLevelFromStack() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, GetDamagedLootFromBase(), GetCapsuleDefinitionByPBSObject(), IsAnyBlockingInRangeWithBeams(), HandleNodeDead(), GetUpdateDictionary(), CollectFacilityNodeLevelFromInComingConnections(), CheckWallPlantingAndThrow() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, ScaleComponentsAmount(), return(), ActivityEvent(), AbortProductionsForOneCharacter(), Perpetuum.Services.ProductionEngine, LineStartInMill(), InsuranceDelete() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetSourceTargetForSecondaryAndSolve(), GetSourceTargetForSecondaryDefinition(), GetSourceTargetForPrimaryDefinition(), GetPossibleMissionSpots(), GetLevelMultiplier(), GetPossibleHarvestableDefinition(), SelectRandomMissionStructure() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetReserchKitMergePrice(), GetProductionLevel(), GetPointExtensionBonus(), GetMaterialExtensionBonus(), PBSCalibrationProgramForgeFacility(), IsOnTrainingZone() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, InviteCycle(), InitCorporationLeave(), InformCorporationMemberTransferred(), GetAllRoles(), FinishLeave(), foreach() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, ForceComplete(), Factory(), AdvanceTarget_Teleport(), CreateDeliveryHelper(), AdvanceTarget_SummonNPCEgg(), AdvanceTarget_SubmitItem(), AdvanceTarget_ScanUnit() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Enter(), DoReinforceEndCheck(), DoEnter(), GetReinforceDetails(), foreach(), GetReinforceCounterMax() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, CreateLocationsDictionary(), CacheMissionData(), CreateLocationInfo(), catch(), GetDataForClient(), GetBonusMultiplierDictionary(), GetCorporationPostFixByMissionCategory() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_use_switch(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_lock_unit() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, AddCategoryToMarket(), foreach(), CreateSellOrder(), for(), CreateWithRandomEID(), Visit(), ToDictionary() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, Save(), Perpetuum.Zones.PBS.DockingBases, return(), ModifyConstructionLevel(), OnDead(), IsVisible() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, PointF(), Perpetuum.Zones, OffsetInDirection(), Normalize(), ToCellCoord(), SqrDistance3D(), RotateCWWithTurns() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, AmmoUnloadState(), AmmoHandlerState(), AmmoLoadState(), ActiveState(), LoadAmmo(), IModuleState (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, AddParticipantsToInfo(), AddStaticInfoDictionary(), CreateTargetsInProgress(), DeleteParticipants(), DisplayComponents(), SnapPopNpcTargetsToPreviousStructures(), SendZoneAdvanceGroupOrder() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, Initialize(), GetRobotComponentOrThrow(), IncreaseHeatLevelByValue(), GetModule(), VisitRobotComponents(), VisitModules(), UseItem() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, catch(), HandleRsaPacket(), HandleLocalRequest(), HandleRequest(), ForceQuit(), OnCharacterSelected() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, OnConnectionDeleted(), IsAnyNodeOutsideOfNetworkRange(), OnConnectionCreated(), MakeConnection(), SetWeight(), Visit() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetChars(), GetBytes(), GetByte(), GetChar(), GetDecimal(), GetDataTypeName() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, MakeName(), MissionTargetInProgressFactory(), MissionTarget(), ToDictionary(), SetPositionComponents(), Scale(), UpdatePosition() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, return(), DrawMissionTargetsOnGraphics(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, HandleRequest(), switch(), SendDrawFunctionFinished(), SendBitmapFinished() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, for(), DeliverObjectiveReward(), DeliverTierReward(), SendTierUnlockMail(), SendIntroMail(), SendObjectiveCompleteMail() (+24 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetMarket(), GetCharacters(), GetItemShop(), GetDockingBaseDetails(), GetPublicContainer(), GetOwnerRefundMultiplier() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, TryMarkIntroMailSent(), season_tier_claims(), MarkObjectiveBonusAwarded(), Perpetuum.Services.Seasons, InsertTierClaim(), InsertRedeemableItems(), InsertRedeemableItem() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, TryActivate(), UseItem(), if(), IConfigurablePortal, IDespawningPortal, Deploy() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): Mill.cs, PerpetuumException(), OnDeleteFromDb(), OnRemoveFromGame(), Perpetuum.Services.ProductionEngine.Facilities, using(), TryNextRound(), RealMaxSlotsPerCharacter() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, GetSupportCandidates(), HasFriendsNeedingSupport(), GetLockByPosition(), IsInAggroRange(), HelpingFor(), IsFriendly(), OnEffectChanged() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, SetRunningProductionId(), PostMassProduction(), PerpetuumException(), Perpetuum.Services.ProductionEngine, VALUES(), ToDictionary(), ToString() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendArea(), AppendDouble(), AppendBool(), ReadUtf8String(), ReadToEnd(), ReadString(), ReadUShort() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, SetIntrusionOwnerAndPoints(), SendSiteInfoToOnlineCharacters(), RefreshEffectBonus(), SetDockingControlDetails(), DeploySAP(), CleanUpIntrusionProductionStack(), DegradeIntrusionProductionStack() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, Enter(), CreateWarmUpEnergyState(), EnergyStateFactory(), DisableFacility(), GetFacilityType(), GetDebugInfo() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetSlotExtensionBonus(), GetShortenedProductionTime(), GetProductionTimeSeconds(), LoadIsOnTrainingZone(), IsOnTrainingZone(), GetStandingPoints(), GetTimeExtensionBonus() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, DockingBaseKilled(), ContainerDestroyed(), DeliverTransportAssignmentAsync(), GetAverageTimeInPast20Days(), GetAdvertisedTransportAssignments(), Get(), GetAssignmentCount() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetAll(), Get(), foreach(), Delete(), GetHighestBuyOrder(), GetExpiredOrders() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, AcceptVisitor(), LootItemMissionTarget(), KillDefinitionMissionTarget(), LockUnitMissionTarget(), ScanContainerMissionTarget(), ResearchMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, AddLock(), GetPrimaryLock(), GetLockByUnit(), GetLockByPositionString(), GetLockByPosition(), foreach() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, SetVoteTopic(), RemoveMember(), SendInsuranceList(), Perpetuum.Groups.Corporations, CanSetVoteTopic(), AddRecruitedMember(), CanDeleteVote() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, AdvanceBonusInGang(), AddToFinishedMissions(), MissionTargetAdvancedAsync(), MissionTargetAdvanceById(), MissionTargetAdvanceByType(), MissionTargetAdvanced() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeUpdate(), SetReinforceOffset(), SetOnlineStatus(), IPBSUsesCore, IsFullyConstructed(), IsReinforced() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, GetThis(), HasAccess(), GetProximityCheckInterval(), OnUpdate(), OnUpdateToDb(), OnInsertToDb(), return() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, OnStopped(), LogoutRequest(), LogGenxyException(), while(), UpdateLogout(), using(), HandleMoveForward() (+19 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, EndPrototype(), EndProduction(), foreach(), CalculateMaterialMultiplier(), CreateWithRandomEID(), CalculatePrototypePrice() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, while(), UnBan(), GetAllChannels(), DiscordPayload, DiscordPinnableMessage(), SessionOnCharacterDeselected(), Perpetuum.Services.Channels (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnGangMemberJoined(), OnGangMemberRemoved(), OnSessionStopped(), AddUnit(), Enter(), OnGangDisbanded(), OnConnectionAccepted() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, return(), GenxyConverter(), Perpetuum.GenXY, HasValue(), ConvertGenxyString(), ConvertIntList(), ConvertLongArray() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, IBulletinHandler, GetNewBulletinEntries(), GetEntryOwner(), GetBulletinList(), DeleteBulletin(), CountEntries() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Container.cs, for(), CheckAccess(), CheckAccessAndThrowIfFailed(), Perpetuum.Containers, IsLogSkipped(), OnDeleteFromDb(), OnSaveToDb() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, Perpetuum.Groups.Corporations, OnCorporationLeave(), OnDocumentTransfer(), DeleteViewerByDocumentId(), foreach(), CorporationDocumentViewer (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Character.cs, DeleteAllSpentPoints(), CharacterFactory(), CreateErrorMessage(), WriteValueToDb(), SetExtensions(), RemoveAccountIdFromCache(), SetExtension() (+18 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, WriteLog(), ToString(), SendProductionEventToCorporationMembersOnCommitted(), SendProductionEventToCorporationMembers(), SetPause(), PerpetuumException(), LoadReservedItems() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, Next(), Back(), Finish(), BuildSeasonScript(), OnIsRecurringChanged(), OnCurrentStepChanged(), OnEndTimeTextChanged() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, TryAcceptVisitor(), switch(), ToString(), ToDictionary(), OnLoadFromDb(), OnDeleteFromDb(), OnInsertToDb() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, GetHashCode(), CommunicateAggression(), Equals(), CommunicateDeath(), NpcBossInfo(), HandleBossOutpostAggro() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, AppendPlayerTopScoresToPacket(), AddToZone(), AcceptVisitor(), IncrementScore(), IsHostileFor(), OnUpdate(), IntrusionCorporationScore() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ScalePrimaryQuantityByType(), ScaleMineralAmount(), ScaleNpcAmount(), ScalePlantFruitAmount(), SetDefinitionAsNpcFromPool(), SetDefinitionAsCPRGFromPool(), SetDefinitionAsMineralFromPool() (+17 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfNotNull_invokes_the_exception_action_before_throwing(), ThrowIfNotNull_throws_when_the_value_is_present(), ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfGreaterOrEqual_throws_at_and_above_the_comparer() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, while(), using(), Stop(), switch(), SetSpeedLow(), Start() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, TryCreateMission(), StartMission(), Update(), RunningMissionList(), RemoveMissionInProgress(), PerpetuumException(), ResetMissionInProgressCollector() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, while(), UpdateIndustrialTarget(), Update(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), SetLock() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), SetPBSObjectHelper(), SetOnlineStatus(), SetReinforceHandler(), SaveHelpersToDb(), OnUpdateToDb() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, AddLeaderboardReward(), Activate(), ExportAsync(), CanExport(), AddTier(), Deactivate(), QueueSaveTier() (+16 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, Factory(), AnyTargetForEventInfo(), CurrentTargetsByType(), HasAnyCachedTarget(), GetKioskMissionInfo(), GetTargetsForMissionStructure(), GetTargetsByProgressUpdate() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, switch(), SaveInfoAsync(), PlaceOneType(), SendDrawFunctionFinished(), MakeASnapshot(), InitPoints() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, Talk(), UnBan(), LeaveAllChannels(), IChannelManager, JoinChannel(), KickOrBan() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Update(), UpdateHostile(), WriteLog(), SetPrimaryDwellTime(), return(), ReturnToHomePosition(), SelectPrimaryTarget() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateRelatedProperties(), UpdateAllProperties(), RobotComponent(), Update(), ToDictionary(), IsValidSlotTo(), Initialize() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, VisitUnitLock(), WeaponModule(), VisitLock(), switch(), using(), UpdateProperty() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SpawnFlocks(), SetSpawnDelay(), SpawnState(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, OnExit() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, DeleteVote(), CastVote(), cast(), CreateVoteDescriptionFromRecord(), if(), GetVote() (+15 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAveragePriceByMarket(), GetGlobalAverageHistory(), GetAllDefaultMarketsEids(), GetAllVisibleMarketsFor(), HandleGetAveragePriceByMarket(), GetTrainingMarketEid() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, UpdateRelatedProperties(), Update(), ToDictionary(), Unequip(), UpdateAllProperties(), OnAction(), InitState() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, OnDeleteFromDb(), GetTimeExtensionBonus(), MoveItemsToStorage(), GetSlotExtensionBonus(), CancelProduction(), CalculateNominalResearchTimeSeconds(), CreateWithRandomEID() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), TerrainUpdateInfo(), switch(), TerrainUpdateMonitor(), Perpetuum.Zones.Terrains, OnLayerUpdated() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, ToDictionary(), return(), TryCollectCoreConsumption(), Perpetuum.Zones.PBS.EffectNodes, OnWarmUpCycle(), OnUpdateToDb(), PBSEffectNode() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFromRunningProductions(), ProductionProcessor(), PerpetuumException(), LoadProductionsInProgress(), ProcessProductionsAsync(), InitProductionDescriptions(), if() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), RemoveAll(), Perpetuum.Services.Insurance, select(), IsPrivateInsured(), InsuranceList(), InsuranceInfoRecordToDictionary() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): Player.cs, using(), UpdateVisibility(), switch(), SendError(), SaveCombatLog(), SetCombatState(), RemoveInvulnerableEffect() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, WriteAllBytesAndMD5(), while(), using(), WriteAllBytes(), ReadAllText(), ReadAllBytes() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, SetValue(), Update(), OnExpired(), MineralNode(), OnDecrease(), MineralNodeEventHandler() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, GetCorporation(), Contains(), Create(), CorporateHangar, CheckAccessAndThrowIfFailed(), AddItem(), catch() (+14 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, areaAction(), action(), GetRandomPassablePosition(), PutPlant(), Perpetuum.Zones.Terrains, GetRandomIslandPosition(), updater() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, SeasonRepository(), PackageRepository(), MainViewModel(), OpenSettings(), OnCurrentModeChanged(), InitializeLookupsAsync(), EconomySinkRepository() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): Item.cs, while(), UpdateRelatedProperties(), ToDictionary(), StackToOrThrow(), UnstackAll(), return(), PropertyModifierCollectionFactory() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SendPacketToWitnessPlayers(), SpreadAssistThreatToNpcs(), Perpetuum.Units, KillAll(), GetItemWorkRangeOrDefault(), GetCoreConsumption(), GetCoreTransferred() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, MissionAdministrator(), MissionExpireCycle(), RemoveCollector(), SetMissionBonus(), GetOrCreateMissionInProgressCollector(), if(), GetOrAddBonusCollector() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, MissionDataCache(), InitMissionResolveInfos(), InitMissionConstants(), InitPossibleMinerals(), InitArtifactInfos(), GetPeriodicMissions(), GetMissionById() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), var(), AddEquipmentSetMembersAsync(), AddActivityRatesAsync(), AddPackageItemsMergeAsync(), AddEquipmentSetThresholdsAsync() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Init(), GetRewardMultiplierByLevel(), CalculateReward(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_scan_mineral() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, using(), DropLootToZoneFromBase(), AddToDictionary(), DropLootToZone(), ConstructionLevelChange(), IsNodeOrphaned(), GetUpdateDictionary() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, IEnergyStateFactory, GetCycleTimeMs(), IEnergyState, ICoreUseHandler, CreateActiveEnergyState(), ActiveRawCoreState(), AddToDictionary() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, UnlockEpAndReset(), LogTransaction(), PackageGenerateAll(), Perpetuum.Accounting, IAccountManager, GetWallet() (+13 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, UpdateHostile(), ToGuardCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), WriteLog(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI.CombatDrones (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), ToString(), InsertToDb(), GetContainer(), GiveUpAssignment(), GiveToVolunteer(), CashInOnSubmit() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): Channel.cs, ToDictionary(), SetMember(), SetPassword(), SetId(), SetTopic(), SendMessageToAll(), SendAddMemberToAll() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), SubscribeLockEvents(), ResetLocks(), Perpetuum.Robots, IsLocked(), IsInLockingRange() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TryCollectCoreConsumption(), AcceptVisitor(), HandlePBSEvent(), DoExplosion(), GetDebugInfo(), GetCoreMinimumFromModules(), OnRemovedFromZone() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, UpdateMissionStructure(), using(), InsertMissionTargetTypeToSql(), GetStandingData(), Init(), InsertDynamicArtifacts(), GenerateMissionAtLocationReport() (+12 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, using(), WaitForLootGenerator(), while(), WritePBSLog(), PushPlayersFromPosition(), if(), InsertPBSLog() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToCharacters(), SendToCharacter(), SendToOnlineCharacters(), SendToClient(), MessageSender(), lock() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, GetSteamIdAsString(), DateTime(), GetSteamId(), SteamEncryptedAppTicket_BDecryptTicket(), if(), ISteamManager (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnUpdate(), OnEnterZone(), OnDead(), OnOnlineStatusChanged(), GetConnectedHighwayTargets(), AcceptVisitor(), CreateActiveEnergyState() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): Mission.cs, Perpetuum.Services.MissionEngine.Missions, ToDictionary(), RandomMission(), ToString(), Init(), GetMissionAverageSeconds(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Unpack(), Repair(), StackMany(), SendErrorMessageToOwner(), GetOwnerAsCharacter(), foreach() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, OnEnterZone(), lock(), AddLoot(), HasAccess(), CanRemoveIfEmpty() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, ConsumeAmmo(), AddProperty(), CalculateEp(), catch(), AcceptVisitor(), GenerateHeat() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, Gang(), Factory(), GetMembers(), GetGangData(), CompareGang(), CanInvite() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, Perpetuum.Services.MarketEngine, RemoveAll(), RemoveItemsByCategoryFlags(), GetMarketOrdersInfo(), GetMarketOrdersCount(), CreatePlasmaBuyOrdersOnExistingGammaBases() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckContainerType(), CheckActiveModules(), BuildMessage(), CheckContainer(), CheckCombatState(), SendClientMessageOnComplete() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, OnRemoteChannelDeactivated(), if(), ProcessNewChannels(), Perpetuum.Zones.RemoteControl, foreach(), GetRemoteChannelByUnit() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, return(), ProcessAll(), IsCloserThan(), GrowPlantOnTile(), GetPlantTypeCountFromRange(), Perpetuum.Zones.Terrains, Clone() (+11 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, foreach(), GetOutpostName(), HandleMessage(), GetStateMessage(), BuildTopicFromState(), Abbreviate() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, UnHealPlant(), return(), SetGroundType(), SetPlant(), Perpetuum.Zones.Terrains.Materials.Plants, IsHealthOnMaximum() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, using(), transaction(), SendMessage(), SendRemovalMessage(), StrongholdPlayerStateManager(), Perpetuum.Services.Strongholds (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), while(), Min(), Perpetuum, Ratio(), Normalize(), LinearInterpolate() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, SpawnNpcOnSuccess(), SendReportToMissionEngine(), Perpetuum.Services.MissionEngine.MissionTargets, OnPresenceExpired(), OnTargetComplete(), AddToDictionary(), AddDirectPresenceToPosition() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, Update(), RemoveNode(), OnNodeUpdated(), MineralNode(), OnNodeDecrease(), OnNodeExpired(), LoadMineralNodes() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Build(), WrapToResult(), WithException(), WithOk(), WithEmpty(), ToClient(), ToAccount() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, Cancel(), BuildPartItems(), BuildRobotItems(), BuildSummary(), Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), OnCloneHeadChanged() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, foreach(), Enter(), Exit(), FillModuleActivators(), Update(), ToHomeAI() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): Npc.cs, return(), ShouldFlee(), OnEnterZone(), Perpetuum.Zones.NpcSystem, HandleNpcDeadAsync(), GetTagger(), IsHostileFor() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, NewRobotDialog(), InitializeComponent(), Close(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views, PickAttributeHead_Click(), PickAttributeChassis_Click() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, WriteAllLines(), Exists(), AppendAllText(), CreatePath(), CreateDirectory(), Perpetuum.IO (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Update(), UnitDespawnStrategy(), UnitDespawnHelper(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect(), Perpetuum.Units (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddBeamAssignmentAsync(), AddAggregateValuesAsync(), AddEntityDefaultsMergeAsync(), AddComponentsAsync(), AddDefinitionConfigAsync(), AddEnablerExtensionsAsync() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Timeout(), ToDictionary(), ToString(), Init(), if(), GetBonusTimeSeconds() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, GetAll(), GetByDefinition(), Get(), Delete(), Add() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Update(), UpdatePresence(), SpawnRandom(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnPresenceExpired(), ResetSpawnTimer() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipant(), if(), Build(), GetWinnerCorporation(), Builder(), WithOutpost() (+10 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), Perpetuum.Services.ProductionEngine, ProductionLogInsert(), ProductionLogList(), ProcessComponentRequirement(), LoadFacilityEidsFromActiveZones(), InsertComponentToSql() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogRandomItemCreated(), Perpetuum.RequestHandlers, using(), UseLotteryItem(), LogActivation(), HandleSparkTeleportDevice() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Market.cs, SeasonActivityEvent(), return(), using(), RecordWeeklyRawMatPurchase(), Market(), PayOutToSeller(), MarketTaxHelper() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Perpetuum.Zones.NpcSystem.AI, IsValidSupportPosition(), HasScreeningFriendly(), HasLineOfSight(), ToHomeAI(), ToAggressorAI(), SnapshotFriendlyPositions() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): Container.cs, GetItems(), CreateAndAddItem(), GetItem(), foreach(), AddItem(), RelocateItems(), ReloadItems() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, Backtrace(), AStarFinder(), AStarLimited(), GetNeighbors(), for(), FindPath() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, UseRemoteChannel(), RemoteControllerModule(), Perpetuum.Modules, SetupEffect(), SyncRemoteChannels(), OnAction() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, TryDoOperationAndCheckAffectedBySlope(), VisitLevelTerraformingOperation(), VisitBlurTerraformingOperation(), tileAction(), ProduceDirection(), ITerraformingOperation, GetSlopeFromBuffer() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, MissionStandingChangeCalculator(), Perpetuum.Services.MissionEngine.Missions, VisitMission(), SelectRewards(), CalculateAllRewards(), CalculateEstimation() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, StringFormatMethodAttribute(), UsedImplicitlyAttribute(), Perpetuum, MeansImplicitUseAttribute(), NotifyPropertyChangedInvocatorAttribute(), PathReferenceAttribute() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TranslatedName(), OpenNewRobotDialogAsync(), Perpetuum.AdminTool.ViewModels, RemoveRow(), foreach(), EntitiesViewModel(), ExportEntityAsync() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ToActiveState(), OnUpdate(), OnWarmUpCycle(), PostCoreSubtract(), WriteLog(), WarmUpCycleWork(), ToWarmUpState() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadTree(), Update(), Perpetuum.EntityFramework, LoadByOwner(), GetName(), Insert() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItem(), LootItemRepository, IsEmpty(), GetByDefinition(), Get() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, return(), QueryPrices(), RealMaxSlotsPerCharacter(), RepairItems(), Repair, if() (+9 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, Create(), AsRepackaged(), AsDamaged(), Build(), if() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, RemoveFromZone(), Update(), SessionlessPlayerTimeout(), ReferenceEquals(), PlayerTimeout(), PopulateNewSessionlessPlayers() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidatePlants(), ValidateTile(), SpawnPlants(), SetPlantInfo(), SetBlockInfo(), RenewMaterial(), NatureCube() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, while(), Perpetuum.Modules, LargeDrillerModule(), if(), OnGathererMaterial(), catch() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawPixels(), DrawNpcPresencesOnGraphic(), DrawPassableInGreen(), DrawNpcFlocksOnGraphic(), CreatePlantMap(), CreateMissionMapByLevels(), CreateAndSave() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, UpdateValidUntil(), WriteBody(), SetRegistration(), ReadBody(), Rent(), SetBody(), OnCreate() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, RefreshBeam(), MakeRelic(), Perpetuum.Services.Relics.RelicManagers, if(), Start(), Update() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_drill_mineral(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_massproduce() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, using(), UpdateProperty(), OnGathererMaterial(), Perpetuum.Modules, switch(), OnAction(), CreateBeam() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), MarketOrder(), PayBackBuyOrder(), ReturnMarketItem(), Perpetuum.Services.MarketEngine, IsAffectsAverage() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionList(), SendRunningMissionListAsync(), ServerAddsParticipant(), Start(), if(), AbortMissionByRequest() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, Init(), GetMissionSpotsFromUnitsOnZone(), GetStaticObjectsFromZone(), GetTerminalSpotsFromZone(), GetAmountByType(), CreateFromSpot(), FromRecord() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, WriteLog(), Perpetuum.Zones.PBS.EffectNodes, Update(), CleanUpState(), Exit(), CollectCoreConsumption() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), ToString(), switch(), SpawnAllMembers(), SpawnOriginSelector(), RemoveAllMembersFromZone(), foreach() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, SetRandomName(), SetItemName(), PerpetuumException(), SetAllowDelete(), ClearAssignmentId(), AcceptVisitor() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextByte(), for(), if(), FastRandom(), return(), NextString() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ClearFlocks(), DynamicPresence(), DynamicPresenceExtended(), OnFlockAllMembersDead(), foreach(), OnFlockAdded() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, foreach(), if(), IsHostile(), IndustrialDrone(), catch(), OnUpdate() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, LootService, LootGeneratorItemInfo(), LoadNpcLootInfosFromDb(), LoadIntrusionLootInfos(), LoadFlockLootInfosFromDb() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, GetHomePos(), GetActiveReinforcments(), ExpireWave(), FindSpawnPosition(), foreach(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+8 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), UpdateState(), Strip(), GetNpcDef(), BuildTopicFromState(), for(), foreach() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, UpdateProperty(), switch(), CalculateValue(), BlobEmissionProperty(), AddProperty(), BlobEmissionModulatorModule() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, TryDoOperationAndCheckAffectedBySlope(), HandleRequest_real(), Perpetuum.RequestHandlers.Zone, lock(), GetSlopeFromBuffer(), foreach(), CheckOneTileBySlope() (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteLong(), WriteFloatBytes(), WriteEscapedString(), WriteInteger(), ToString(), Perpetuum.GenXY, WriteArray() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), foreach(), if(), LoadFieldsAsync(), Load(), LoadAsync() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Keywords_that_still_carry_meaning_are_reported_too(), ConnectionStringSupportTests, Every_rejected_keyword_is_reported_in_one_pass(), Keyword_matching_ignores_case(), A_reported_keyword_can_be_found_in_the_original_string(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, OnUpdate(), MobileTeleport(), OnEnterZone(), if(), GetTeleportDescriptions(), AcceptVisitor() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, TryAddNew(), SuggestNextPresenceId(), SaveAll(), ResolvePresenceName(), Perpetuum.AdminTool.ViewModels, ResolveEntityName(), ReloadAsync() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, FlushLogInfos(), FlushInsertList(), EnqueSuccesLogInfo(), catch(), RunTestParallel(), while() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ValidateGenxy(), TryAddNew(), Save(), OnFilterTextChanged(), ExportTemplateAsync(), MatchesFilter(), Discard() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CleanupAllAttackers(), CheckMessage(), CheckReinforcements(), CheckState(), foreach(), GetHomePos() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, SpawnRandomFlock(), RemoveFlock(), Update(), OnUpdate(), RandomFlockSpawner(), Perpetuum.Zones.NpcSystem.Presences (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, GetRandomWeather(), for(), GetCurrentWeather(), GetNextWeather(), Update(), WeatherInfo() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, foreach(), ApplyFieldEffect(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), ApplyEffect(), GetTargetsByPosition() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, return(), RefreshPBSFacility(), RemovePBSBase(), ProductionManager(), Stop(), Update() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateObjective(), BuildUpdate(), BuildUpdateLeaderboardReward(), BuildInsertTier(), BuildUpsertActivityRate(), BuildUpdateTier(), Perpetuum.AdminTool.Seasons (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, GetEffectsByCategory(), GetEffectByToken(), CanApplyEffect(), ContainsOrPending(), EffectPropertyUpdateHelper, RemoveEffectsByType(), RemoveEffectsByCategory() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, if(), AllowExtras(), GetLines(), Clamp(), IsNickAllowedForPlayers(), IsAttributeName() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnDeleteClick(), catch(), if(), InitializeComponent(), OnReloadClick(), OnSaveClick() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), ToDebugDictionary(), Perpetuum.Services.Relics, OnUpdate(), OnRemovedFromZone(), isLifeSpanExpired(), IsAlive() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, PerpetuumException(), IsSparkUnlocked(), GetUnlockedSparkData(), Perpetuum.Services.Sparks, DeactivateSpark(), GetSpark(), GetActiveSparkId() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, EnableModifiers(), SetType(), Perpetuum.Zones.Effects, SetOwnerToSource(), SetSource(), WithToken(), WithTargetSelector() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): Gate.cs, IsVisible(), GetUnitsWithinRange2D(), GetDebugInfo(), IsHostileFor(), PerpetuumException(), OnRemovedFromZone(), OnEnterZone() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, QueueSave(), OnIsRecalculatingChanged(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), UpdateSinkWarning() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), Perpetuum.EntityFramework, Get(), Exists(), EntityDefaultReader(), foreach() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Reset(), Send(), sizeof(), AppendTarget(), AppendInt(), AppendLong() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetMaxSparkTeleportCount(), GetAllSparkTeleports(), GetCommon(), GetCostFromDescriptions(), GetCostFromSparkTeleports(), foreach() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), while(), SetMany(), HasFlag(), for(), Any() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTop10LeaderboardAsync(), Perpetuum.AdminTool.Seasons, LoadTodaysDailyObjectivesAsync(), LoadTierDistributionAsync(), LoadParticipantCountAsync(), LoadObjectivesAsync(), LoadObjectiveCompletionAsync() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, GetAll(), AddUnit(), AddDefaultUnit(), AddUserUnit(), RemoveUnit(), IZoneUnitService (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, MakeRelic(), Perpetuum.Services.Relics, RollNextSpawnTime(), IsValidPos(), catch(), Update(), Stop() (+7 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnHeadDefinitionChanged(), ModuleData, CategoryFlagsMask(), for(), OnChassisDefinitionChanged(), SerializeSlots(), OnLegDefinitionChanged() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Parameters_are_passed_through_by_name(), Execute_returns_one_record_per_row(), ExecuteScalar_returns_the_first_column_of_the_first_row(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Execute_on_no_rows_returns_an_empty_list(), Timeout_is_propagated_to_the_command() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, AddThreshold(), CreateSet(), AddMember(), Perpetuum.AdminTool.ViewModels, OnSelectedSetChanged(), LoadSetDetailAsync(), EquipmentSetsViewModel() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), USING(), SeasonRepository, while(), WITH(), LeaderboardEntryRow(), for() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, AcceptVisitor(), if(), Insert(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonStatus(), var(), SeasonAddObjective(), SeasonAddLeaderboard(), SeasonActivate(), Perpetuum.Services.Channels.ChatCommands, SeasonRedeliverLeaderboard() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Perpetuum.Services.Relics, Position(), GetRelicInfo(), HasPosition(), if(), RelicSpawnInfoRepository() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Exit(), FindCoverPosition(), FindNewCoverPositionAsync(), Enter(), IsValidCoverPosition(), IsAtScreenTarget(), FindScreenPath() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, GetCleanDamages(), AddProperty(), CalculateCleanDamages(), Perpetuum.Modules.Weapons, if() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), IsFreelancerCorporation(), return(), Perpetuum.Groups.Corporations, GetFreelancerCorporation(), GetBySchool() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetMarket(), GetDockingBase(), GetItemShop(), GetDefaultDockingBases(), foreach(), LoadUnitOrThrow(), GetTrainingDockingBase() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, Enter(), ActiveEnergyState(), ApplyCurrentEffect(), EnergyStateFactory(), ActiveWork(), SaveToDb(), WarmUpEnergyState() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, CreateItems(), Activate(), LoadRedeemableItemById(), ListGoodiePacks(), GetGoodiePacks(), GetMyRedeemableItems(), GetNonRedeemedCampaignIds() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnProcessNode(), FindPath(), FindPathAsync(), GetHashCode(), OnPathFinderDebug(), Perpetuum.PathFinders (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetByIDFromDB(), CreateRelicInfoFromRecord(), ToDictionary(), RelicInfo(), GetLevel(), GetEP() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ReloadAsync(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnFilterTextChanged(), catch(), TryAddNew() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, Perpetuum.Services.Sessions, OnConnectionAccepted(), OnSessionRsaKeyReceived(), IsOnline(), OnSessionDisconnected(), foreach(), catch() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, SetRole(), Perpetuum.Groups.Gangs, OnGangMemberRemoved(), JoinMember(), if(), Finish() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, Perpetuum.PathFinders, TestPath(), while(), ToString(), if(), foreach() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SuggestNextDefinition(), ResolveName(), ReloadAsync(), SaveAll(), RemoveSelected(), OnSelectedRowChanged(), NpcLootViewModel() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), Perpetuum.Zones.Scanning.Results, MineralScanResultRepository(), GetAll(), if(), InsertOrThrow() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WaitForStop(), TerrainFactory(), TryInitUpnp(), using(), switch(), GetContainer(), Start() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, RemoveEffect(), OnZoneEffectAdded(), OnZoneEffectRemoved(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), if() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetListable(), SetDescription(), SetId(), SetLandingSpot(), SetActive(), UseTimeout(), SelectTypeByZones() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetPublicContainer(), FieldTerminal(), GenerateName(), GetFieldTerminalInfo(), catch(), UseItem() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, PrivateAlliance, return(), Perpetuum.Groups.Alliances, DefaultAlliance, Create(), IsMember() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Update(), Get(), ChannelMember(), ChannelMemberRepository, Delete(), Perpetuum.Services.Channels (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), InsertOrUpdate(), InsertStandingLog(), Perpetuum.Services.Standing, GetStandingLogs(), GetStandingForCharacter() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, KeepOutDist(), IsInRangeOfBaseOrTeleports(), IsValid(), IsKeepOutMaterial(), GenerateNoise(), FindStartPosition(), CreateMineralNode() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Exists(), EntityDefault(), CalculateVolume(), ToString(), TryGet(), Perpetuum.EntityFramework (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, LevelTerraformingOperation(), ConsumeAmmo(), if(), GetTerraformingOperation(), CreateBeam(), TerraformMultiModule() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateDelayState(), Perpetuum.Zones.NpcSystem.Presences, if(), SpawnFlock(), Init(), OnUpdate() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), Position(), IntersectsWith(), GetPositions(), GetOffset(), GetRandomPosition(), GetHashCode() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnVmPropertyChanged(), OnRemoveSelectedClick(), OnSaveClick(), OnAddLanguageClick(), InitializeComponent() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, InitStateMachine(), OnWaveSpawn(), OnPresenceExpired(), LoadFlocks(), if() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, Init(), IEscalatingFlocksReader, foreach(), GetMaxLevelForPresence() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): Egg.cs, OnUpdate(), CheckSummoners(), EndProgressBar(), Egg(), ClearSummoners(), Validate(), StartProgressBar() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, Remove(), GetStandingsList(), GetStandingLogs(), Init(), Perpetuum.Services.Standing, ReloadStandingForCharacter(), GetReputationFor() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, IDecorHandler, DeleteDecor(), DecorObjectsToDictionary(), DrawDecorEnvironment(), DeleteDecorSql(), UpdateDecorSql() (+6 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Slice(), Intersect(), SqrDistance(), if(), FromRadius(), Distance() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, while(), Update(), Stop(), RunAction(), Perpetuum.Zones.Terrains.Materials.Minerals, lock() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, CreateLocalRequest(), DeselectCharacter(), SelectCharacter(), SignIn(), ForceQuit(), Perpetuum.Tests.Fakes.Sessions (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), foreach(), CleanupAllAttackers(), GetHomePos(), FindSpawnPosition() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), UpdateCorporation(), ToWorldPosition(), DoAoeDamage(), CheckLinearPath(), Perpetuum.Zones, FindWalkableArea() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfFalse(), if(), Perpetuum, ThrowIfError(), return(), exceptionFactory() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), Perpetuum.Modules.RemoteControl, OnApplyingEffect(), OnStateChanged(), OnAction(), RemoteCommandTranslatorModule() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), return(), IsCategory(), IsUniqueCategoryFlags(), Perpetuum, IsCategoryExists() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, MissionInProgressCollector, NofRunningMissions(), Perpetuum.Services.MissionEngine.AdministratorObjects, RemoveMissionInProgress(), Reset(), GetMissionsInProgress() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Perpetuum.Services.MissionEngine, Update(), switch(), Start(), DisplayMissionSpotsProcess(), DoBeams() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), OnDisconnected(), IsConnected(), OnProcessOutputRawData(), Dispose(), CreatePacket() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadPricingTraceAsync(), LoadGatherBreakdownAsync(), LoadCoveredMaterialsAsync(), LoadDerivedMaterialsAsync(), LoadNicFlowAsync(), LoadOrdersAsync(), Perpetuum.AdminTool.AutoMarket (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CheckTargetForForgeAndThrowIfFailed(), OnInsertToDb(), LookUpTargetFromConfig(), IsBetterThanOther(), if() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, LookingForHostiles(), AddThreat(), CallingForHelp(), foreach(), if(), UpdatePseudoThreats(), RemovePseudoThreat() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), SetLoots(), PopRelic(), IRelic, Init(), IsAlive() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, switch(), TrainingExitStrategy(), CreateRewardItems(), CharacterWizardInfo(), Perpetuum.Zones.Teleporting.Strategies, foreach() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, return(), if(), Perpetuum.Groups.Alliances, GetAllRoles(), IsAnyRole(), AllianceNameOrNickTaken() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, CancelShutdown(), HostShutDownManager(), if(), CreateShutdownTask(), StateToDictionary() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): Position.cs, for(), DirectionTo(), Equals(), while(), TotalDistance2D(), Point(), GetUlongHashCode() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, foreach(), EnqueueNewUpdates(), GetVisibleArea(), if(), ForceUpdateGrids(), Update() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadCorporationInfo(), LoadAll(), GetPureCorpsByAlliance(), GetPureCorporationFromAllianceByPostFix(), IsAllianceDefault(), GetMegaCorporationEids() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, SaveNewPackage(), LoadSelectedDetailAsync(), BuildEnglishNameMap(), LoadAsync(), DeletePackage(), AddItem(), OnFilterTextChanged() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckCombatState(), CheckActiveModules(), if(), CheckPvpState(), GetFieldTerminal(), CheckFieldTerminalRange() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, NewMassMailCount(), foreach(), DeleteMail(), if(), ListFolder(), return() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ProcessOverheat(), RemoveAllOverheatEffects(), switch(), Decrease(), AddOverheatEffect(), OverheatHandler() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorDelete(), SampleDecorEnvironment(), SpreadDecorChanges(), Perpetuum.Zones.Decors, InsertDecorSql(), DrawDecorEnvironment(), DecorObjectsToDictionary() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), SwitchZoneDegrade(), HandleLocalRequest(), SendMessageToAll(), LockOrUnlockZoneLayers(), if(), foreach() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, return(), Perpetuum.AdminTool.Economy, while(), var(), LoadPriceIndexAsync(), if() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), NullMineralNodeRepository, Update(), GetAll() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, CreateArea(), FixZ(), Position(), SaveLayers(), Perpetuum.Zones, IsWalkable() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), ToString(), ScaleComponents(), SearchForAvailableComponents(), ProcessComponentRequirement(), SpawnRequiredComponentsAdmin(), ToDictionary() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Silence_is_reported_against_a_threshold(), The_gap_still_in_progress_does_not_count_towards_the_longest(), The_longest_gap_is_the_widest_interval_between_two_receives(), The_longest_gap_survives_shorter_gaps_that_follow_it(), Perpetuum.Tests.Unit, A_new_connection_has_not_been_silent() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, IsInRangeOf3D(), AppendTopScoresToPacket(), IncrementPlayerScore(), GenerateSpecimenProcessingItemList(), GetItemInfo(), while(), PlayerItemProgress (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, Perpetuum.Zones.RemoteControl, OnAggression(), IsHostilePlayer(), OnUnitLockStateChanged(), OnUpdate(), IsDetected(), AcceptVisitor() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RefreshAsync(), OnIsLoadingChanged(), if(), QueueSaveBasketItem(), Perpetuum.AdminTool.ViewModels, foreach() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, nameof(), LoadCloneAsync(), SeedTranslations(), OnCloneSourceChanged(), NewItemDialogViewModel(), SaveAsync(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, SaveAll(), ResolveSpawnName(), TryAddNew(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), PresencesViewModel() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), if(), GeoScannerModule(), MiningProbeAccuracy(), ConsumeAmmo(), AddProperty() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Prepare(), IndexOf(), FakeDbCommand(), Perpetuum.Tests.Fakes.Data, ExecuteReader(), Dispose() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Create(), Observable, if(), foreach(), Subscribe(), OnSubscribe() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), Perpetuum.EntityFramework, LoadTree(), Insert(), GetName(), LoadByOwner(), GetFirstLevelChildrenByOwner() (+5 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), IndustrialValueManager, if(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Remove(), foreach() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, InfoBuilder(), if(), Visit(), Perpetuum.RequestHandlers, HandleRequest(), catch() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Perpetuum.Services.Economy, catch(), EconomySnapshotService, if(), Init(), Stop() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdatePlayerVisibility(), UpdateVisibilityOf(), UpdateVisibility(), IsVisible(), Perpetuum.Units, IsInRangeOf3D(), GetUnitsWithinRange2D() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindSpawnPosition(), CalculateCost(), CompareTo(), FindNextRoamingPosition(), Distance(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetDefinitionsByCategoryFlag(), Perpetuum.EntityFramework, IEntityDefaultReader, GetByName(), TryGet(), GetByEid() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, ReleaseAllUpnp(), Stop(), TypedParameter(), return(), InitGame(), foreach(), catch() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), if(), UnstackAmount, HandleRequest(), Perpetuum.RequestHandlers (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, GetServerInfo(), IServerInfoManager, if(), Deserialize(), PostCurrentServerInfoToWebService(), ServerInfo (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, OnShowFlocksClick(), OnSaveClick(), PresencesView(), while(), OnReloadClick() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, GetCorporationHangarRentInfo(), AcceptVisitor(), CorporationHangarRentInfo, AddItem(), ToDictionary(), PerpetuumException() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToDictionary(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, ToString(), FlockFactory(), OnFlockNpcCreated() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendBitmapFinished(), SendDrawFunctionFinished(), while(), switch(), ArgumentOutOfRangeException(), MissionTargetSuccessLogEntry, DrawEllipseOnPoint() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), CheckCombatState(), CheckActiveModules(), UnequipAmmo (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, Perpetuum.AdminTool.EquipmentSets, SetIdExpr(), RawSqlChange(), BuildInsertSet(), BuildDeleteSet(), BuildDeleteThreshold() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ProductionInProgressRepository(), switch(), ToDictionary(), ResumeProduction(), ProductionInProgress(), if(), GetAll() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, GetGangByMember(), DisbandGang(), CreateGang(), ChangeLeader(), GetGang(), JoinMember() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCellCoordIndex(), foreach(), GetCell(), for(), FloodFill(), while() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Perpetuum.Zones, CancelLogout(), EnqueueLayerUpdates(), NullZoneSession, Stop(), SendPacket() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, HasActivePresence(), for(), GetNextPresence(), GetAllActivePresences(), GetActivePresence(), ToString() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SendDeviceCreated(), SendDeviceDead(), OnUnitsFound(), ReloadRegistration(), SetDespawnTime(), IsAllProbesVisible(), GetMaxRegisteredCount() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refine(), RealMaxSlotsPerCharacter(), Refinery, return(), RefineQuery(), GetMaterialExtensionBonus() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, GetDisplayType(), Equals(), DeleteFromDb(), GetAsUnit(), DebugDictionary(), return(), ToDictionary() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, Perpetuum.Services.MissionEngine.Missions, ToDictionary(), ToString(), MissionStandingChange(), MissionStandingRequirement(), CheckStanding() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, if(), AcceptVisitor(), CorporateHangarFolder, CreateCorporateHangarFolder(), AddItem(), Perpetuum.Groups.Corporations (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), Init(), MissionAgent(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, FromRecord() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, Initialize(), OnDead(), catch(), CheckDefinitionRelatedConditionsOrThrow(), GetConstructionRadius(), using(), OnSummonSuccess() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), ToString(), Perpetuum.Services.RiftSystem, IsExcluded(), IN(), GetExclusionCategories(), ICustomRiftConfigReader (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), ChangeAmmo(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), MineralConfigurationReader, Perpetuum.Zones.Terrains.Materials.Minerals, return(), ReadAll(), MineralConfiguration (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Point(), Factory(), FeedbackTypeSelector, switch(), Perpetuum.Zones.Terrains.Terraforming, VisitTerraformingOperation(), VisitLevelTerraformingOperation() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Push(), while(), Update(), StackFSM, Perpetuum.StateMachines, Clear() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, GetQueueInfoDictionary(), catch(), EnqueuePlayer(), Factory(), foreach(), Update(), QueueItem (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithTarget(), WithState(), WithType(), WithSlot(), Perpetuum.Zones.Beams, IBeamBuilder (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, IsMedicineLeft(), Initialize(), HealWallsInRadius(), CreateDeployableItem(), GetWallHealerRadius(), GetWallHealerCycleTime(), OnUpdate() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LoadAllValidators(), TwoPointIslandValidator(), TargetSelectionValidator(), IsTargetSelectionValid() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTotalNicAsync(), Perpetuum.AdminTool.Economy, LoadTop10CorpAsync(), while(), LoadAllBalancesAsync(), LoadIdleNicAsync() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Refresh(), catch(), if(), InsurancePriceRefreshService, Perpetuum.Services.Insurance, Start() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, IsInAlarmSwitchRange(), catch(), CreateSuccessBeam(), GetUseResult(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, Update() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, OpenMail(), SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail, using(), SendWelcomeMailBeginTutorial(), NewMailCount(), ListMails() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, SetFlag(), ToString(), return(), Unit, UnitStates(), OnArmorChanged() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Distance(), GetNonDiagonalNeighbours(), DirectionTo(), GetNearestPoint(), FloodFill(), Perpetuum, while() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsOverlappingWithCategory(), IsUnitWithCategoryInRange(), Perpetuum.Zones, UpdateUnitRelations(), GetUnitsWithinRange2D(), GetTeleportColumns(), GetUnitOrThrow() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToCharacter(), SendToOnlineCharacters(), SendToCharacters(), SendToClient(), SendToAccount(), IMessageSender (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), UpdateVisibility(), OnUpdate(), OnAggression(), IsFriendly(), Kill() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), RelocateItems, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Perpetuum.Network, Connect(), OnReceived(), if(), EnqueueCompletionSource(), SendHandshake() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), SetRenewRequired(), Perpetuum.Modules.EffectModules, SetupEffect(), RemoveEffect(), if() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomDummyDecoyOthers(), FilterByMissionLevel(), FilterByRaceID(), GetRandomByMissionLevelAndRaceID(), Perpetuum.Items.Templates, GetRelatedTemplate() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), RunTask(), SetSpawnDelay(), SpawnNextWave(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, IsValidSpawnPosition(), FindSpawnPosition() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Perpetuum.Groups.Corporations, GetProximityProbeEids(), values(), return(), GetMaximumProbeAmount(), Get() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Init(), AddToDictionary(), if(), DockingBaseMapVisibility(), SetNetworkVisibleOnTerritoryMap(), Perpetuum.Zones.PBS (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): Damage.cs, DamageInfo(), CalculateDamages(), DamageBuilder, Damage(), CalculatePlantDamages(), WithAllDamageTypes(), WithDamages() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, Perpetuum.Zones.PBS.ProductionNodes, TryCollectCoreConsumption(), ToDictionary(), OnUpdate(), IsContributing(), CreateWarmUpEnergyState(), GetLevelIncrease() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, ToInsertString(), RecordToDictionary(), valueFactory(), RecordsToDictionary(), Perpetuum.Data, GetStepper(), IsDBNull() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyOptimalRange(), ModifyFalloff(), Perpetuum.Items.Ammos, ModifyCycleTime(), GetParentRobot(), Ammo (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, Perpetuum.Zones, CancelLogout(), IZoneSession, EnqueueLayerUpdates(), Stop(), SendBeamIfVisible() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionsByAggregateField(), GetPrerequiredExtensionsOf(), Perpetuum.Services.ExtensionService, GetRequiredExtensions(), GetExtensionPrerequireTree(), GetExtensionIDByName(), GetExtensionName() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ItemProperty(), AppendToPacket(), foreach(), IsRelated(), AddToDictionary(), UpdateIfRelated(), ToDictionary() (+4 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, Install(), foreach(), if(), Record(), WhenNonQuery(), When() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), Get(), Delete(), Perpetuum.Services.Channels, HasMembers(), Insert() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), OnTargetScanned(), if(), ScanItems(), Perpetuum.Zones.Scanning.Modules, ContainerScannerModule (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): Module.cs, Unequip(), ToDictionary(), UpdateProperty(), Perpetuum.Modules, BuildModuleInfoPacket(), GetPropertyModifier(), ParentIsPlayer() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, BoundingArea(), Update(), using(), HighwaySegmentInfo, Start(), Perpetuum.Zones.PBS, IsPointWithinRange() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, foreach(), BuildStatChanges(), ComputeDeleteChanges(), ComputeChanges(), BuildInsertEntityWithStats(), AddIfChanged() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), while(), WriteLayerAndMD5(), MoveLayerFile(), CreateLayerPath(), MD5() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewItem, UpdateCategory(), RemoveComponent(), if(), foreach() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, OnValidate(), CreateFromDictionary(), ItemsFromDictionary(), ItemScoreSum(), OnBuild(), ModulesFromDictionary(), RobotTemplateFactory() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectEnvironmentData(), FromDictionary(), ListEnvironmentDescriptions(), CollectBlockingHeight(), SampleEnvironment(), ToPosition() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, CompareTo(), ToDictionary(), if(), return(), GetHashCode(), TierInfo() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnDeleteEntityClick(), OnDiscardClick(), OnAddStatClick(), OnSaveClick(), OnPickCategoryClick() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, DeleteMember(), Delete(), UpdateLeader(), GetAll(), Insert(), GetGangIDByMember(), Update() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), Perpetuum.Services.Standing, IStandingRepository, GetStandingForCharacter(), InsertStandingLog() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Update(), catch(), Save(), if(), Perpetuum.Zones.CombatLogs, Log() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, if(), foreach(), GetEnumerator(), GetLevel(), GetAll(), CharacterExtensionCollection() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), GetColorBySpotType(), foreach(), DrawEllipseOnPoint() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, RawSqlChange(), foreach(), BuildInsertPackageItem(), BuildUpdatePackage(), BuildInsertPackageWithItems() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, return(), using(), while(), Perpetuum.Zones.PlantTools, foreach(), CountNonDiagonalPlants(), GetTargetPlantType() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, SetupEffect(), OnAction(), Perpetuum.Modules, OnError(), NoxModule(), if() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasAllRoles(), CleanUpCharacterPBSRoles(), CleanUpHangarAccess(), ClearRole(), GetRelatedRemoveAccess(), GetHighestContainerAccess(), IsAnyRole() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, BuildPath(), while(), UpdateHostiles(), ProcessHostiles(), SetLockForHostile(), TryPriorityStrategy(), if() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Contains(), Clear(), ToDebugString(), GetOrAddHostile(), ThreatManager, Remove() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfig(), ZoneRiftConfigRepository(), ZoneRiftConfigReader(), Perpetuum.Services.RiftSystem, GetMaxLevel(), GetZoneConfig() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnSaveClick(), InitializeComponent(), OnAddClick(), OnRemoveClick(), FlocksView(), OnReloadClick() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, ToAsync(), if(), TimedProcess(), Perpetuum.Threading.Process, CompositeProcess(), while() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsToken(), ContainsEffect(), foreach(), Remove(), if(), EffectHandler(), OnEffectChanged() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), Update(), AddSummoner(), OnSummonSuccess(), Enter(), Exit(), if() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetDockingBase(), foreach(), CreateSystemStorage(), CheckFacilitySlots(), return(), InitConnected(), OnRemoveFromGame() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), Perpetuum.Services.Relics, RelicZoneConfigReader(), RelicZoneConfig(), GetZoneRelicConfiguration(), GetMax() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), foreach(), IsAllNotIdle(), if(), switch() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToDictionary(), ToString(), ZoneMissionTarget(), ProgressCounter(), DropLootFromSecondaryDefinitionToZone(), foreach(), if() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, WriteLog(), ToRetreatIndustrialDroneAI(), ToAggressorAI(), Update(), UpdateIndustrialTarget(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindNextRoamingPosition(), CompareTo(), while(), TryGetMaxHomeRange(), foreach(), GetHashCode(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ShouldStopFleeing(), ToAggressorAI(), FillModuleActivators(), WriteLog(), Enter() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertFloat(), ConvertLong(), ConvertIntArray(), ConvertInt(), foreach(), if(), SerializeObject() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingsList(), GetReputationFor(), GetStandingLogs(), TryGetStanding(), Perpetuum.Services.Standing, IStandingHandler (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Multiply(), AppendToPacket(), AddToDictionary(), ArgumentOutOfRangeException(), Add(), ResetToDefaultValue(), ToString() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, RemoveFirstProcess(), Stop(), Start(), RemoveProcess(), AddProcess(), foreach() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, StartServer(), StopServer(), while(), PerpetuumServerService2(), ExecuteAsync(), Perpetuum.ServerService2 (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, if(), CalculateValue(), UpdateBlob(), Perpetuum.Zones.Blobs, Update(), BlobEffectProperty() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, MakeRelic(), Perpetuum.Services.Relics, RollNextSpawnTime(), RefreshBeam(), if(), OutpostRelicManager() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, while(), ToString(), ToArea(), Perpetuum.Collections.Spatial, GetHashCode(), IsNeighbouring(), GetNeighbours() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, A_stale_login_with_no_session_behind_it_is_reported_as_a_flag_left_set(), A_stale_login_still_holding_its_session_is_reported_with_its_silence(), return(), Perpetuum.Tests.Unit, LoadAccount(), private() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), AddFlock(), OnFlockAdded(), foreach(), if(), Log(), CreateAndAddFlocks() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Insert(), GetIssuerCorporationByCategory(), DeleteFromDb(), Init(), FromRecord(), ContainerLocator, switch() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), LogTransaction(), return(), PerpetuumException(), GetMemberRole(), CancelAllCorporationOrders(), CanPayOut() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetRandom(), TargetPropagatedPrimary(), TryInvokeStrategy(), TargetWithinOptimal(), TargetClosest(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Services.TechTree, Perpetuum.Log, ToDictionary(), CharacterTechTreeLogger() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, if(), Get(), GetEnumerator(), GetUpdatedProperties(), Add(), OptionalPropertyChangeEventHandler() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnRemovedFromZone(), ToDictionary(), Perpetuum.Zones.Teleporting, if(), AcceptVisitor() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnSaveClick(), InitializeComponent(), OnTestClick(), OnCancelClick(), Perpetuum.AdminTool.Views, ConnectionSettingsWindow() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): SAP.cs, using(), SendSAPPlayerInfoPacketToPlayer(), if(), OnTakeOver(), OnRemove(), ExtendTimerOnce(), foreach() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, catch(), AddOwnerIncome(), GetMySitesLog(), using(), foreach(), Perpetuum.Zones.Intrusion (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, UpdateVisibility(), Perpetuum.Zones.RemoteControl, IsQualifyingTarget(), UpdateUnitVisibility(), IsInRangeOf3D(), if() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Update(), Perpetuum.Accounting, PerpetuumException(), return(), Insert(), GetAll(), AccountRepository (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, return(), PerpetuumException(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PlantHarvester(), if(), HarvestPlant() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, if(), Equals(), GetHashCode(), FromDbDataRecord(), Extension(), ToString() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, for(), DocumentedNames(), Every_documented_stored_procedure_exists(), Every_documented_function_exists(), StoredProcedureConformanceTests, while() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), TryCollectCoreConsumption(), PostCoreSubtract(), GetDebugInfo(), Perpetuum.Zones.PBS.ArmorRepairers, OnUpdate(), OnEnterZone() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Start(), _updater(), Stop(), Perpetuum.Threading.Process, Update(), CompositeProcess() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, LootGenerator(), GetInfos(), Generate(), foreach(), if(), GetGenerators() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Log(), ChannelLogger(), if(), IChannelLogger, ChannelLoggerFactory(), Perpetuum.Services.Channels (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, AddProperty(), ActiveModule(), SendModuleStateToPlayer(), SendModuleErrorToPlayer(), HandleOffensivePVPCheck(), ModifyValueByOptimalRange(), IsInRange() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Perpetuum.Data, if(), Insert(), InsertAndGetIdentity(), foreach(), Update() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), while(), LoadInsuranceCoverageAsync(), EconomySinkRepository() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, if(), Add(), foreach(), BeamService(), Clear(), Perpetuum.Zones.Beams (+3 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, Perpetuum.Accounting, AccountWallet(), GetBalance(), if(), OnCommited(), OnBalanceUpdating() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnUpdate(), AuthorizedCorpOfficers(), foreach(), OnEnterZone(), Kill(), IsDeconstructAllowed(), JoinChannel() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): Item.cs, CheckOwnerOnlyCharacterAndThrowIfFailed(), CanStackTo(), AddPropertiesToDictionary(), GetBasePropertyModifier(), if(), foreach(), UpdateAllProperties() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, catch(), CheckTradersAndThrowIfFailed(), HandleRequest(), using(), TradeAccept(), Perpetuum.RequestHandlers.Trades (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, RealMaxSlotsPerCharacter(), GetFeeExtensionBonus(), InsuranceQuery(), Perpetuum.Services.ProductionEngine.Facilities, GetSlotExtensionBonus(), GetInsuranceDays(), GetTimeExtensionBonus() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, CheckLoadableAmmo(), Perpetuum.Modules, ClearChildren(), ConsumeAmmo(), GetAmmo(), InitAmmo(), VisitAmmo() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), if(), OnAddThresholdClick(), OnReloadClick(), InitializeComponent() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnShowAllCategoriesClick(), OnReloadClick(), OnCategoryTreeSelectedItemChanged(), EntitiesView(), OnApplyCategoryClick() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Perpetuum.Tests.Fakes.Sessions, Stop(), SendStateToClient(), Start(), Update(), EnqueueAccount() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, Perpetuum.Accounting.Characters, if(), GetWallet(), CharacterWalletHelper(), TransferCredit(), SubtractFromWallet() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ToDictionary(), RelayInfo, RelayInfoBuilder(), if(), ConfigOnlyAllowAdmins(), Factory() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram(), Perpetuum.Services.ProductionEngine, GetPrototypePair(), GetResultingDefinitionFromCalibrationDefinition(), IsItemResearchable(), GetProductionPriceModifier() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, Scoop(), OnBeforeRemovedFromZone(), RemoveFromZone(), OnUpdate(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl, SetCommandRobot() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), OnReceived(), TcpConnection(), while(), OnProcessReceivedRawData(), if(), Disconnect() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), GetLocalPublicContainer(), PaybackHalfCollateral(), PaybackReward(), if(), PaybackCollateral(), DeleteFromDb() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), Delete(), IReadOnlyRepository, IRepository, GetAll(), Get() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), Perpetuum.Data, TransactionScope(), Query(), DbQueryFactory(), CreateTransaction() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, TerraformHandler(), EnqueueTerraformingOperation(), SendAffectedPositions(), foreach(), if(), ProcessAffectedPositions(), DequeueTerraformingOperations() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Describe(), AttributeFlagsCatalog(), Bit(), Set(), IsSet(), Perpetuum.AdminTool.Entities (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), ToDictionary(), MissionBonusCollector, ActiveBonuses(), AddBonus(), GetBonusWithConditions() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Close(), ChangeDatabase(), BeginTransaction(), FakeDbConnection(), Open(), Perpetuum.Tests.Fakes.Data (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, ApplySnapshot(), OnIsQueuedChanged(), OnPropertyChanged() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Perpetuum.Zones.Eggs, foreach(), Initialize(), OnSummonSuccess(), if(), IsHostileFor() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), if(), Perpetuum.Zones.Terrains, GetValue(), GetArea(), SetValue(), CopyFromStreamToArea() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, CheckNonConcreteAndThrow(), for(), IsPositionValidForPlantingOrThrow(), if(), PlaceConcreteOrThrow(), PlantSeedDeployer(), PutPlantOrThrow() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildReinforcePacket(), CalculateTime(), BuildIntrusionPacket(), foreach(), Perpetuum.Zones.Scanning.Scanners, GetRandomModifier() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, GetExpiredVolunteers(), GetVolunteer(), AddVolunteer(), ClearVolunteer(), TakeOverCeoRole(), IVolunteerCEOService (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, MarketCleanUpService(), catch(), foreach(), if(), CleanUp(), Update() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, foreach(), ExtensionPickItem(), AddRow(), Initialize(), LoadFromClone(), Perpetuum.AdminTool.NewRobot (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, ToPosition(), Vector2(), Position(), GetNeighbours(), for(), Point(), if() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if(), ShieldGeneratorModule() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToString(), Extension(), CreateFromDataRecord(), GetEnablerExtension(), Perpetuum.Services.TechTree, ToDictionary(), GetHashCode() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, ExecutionTimeOf(), action(), CreateUpdateProfiler(), Perpetuum, Profiler, return() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Start(), IsUpdateValid(), foreach(), ProcessQueue(), EnqueueMove(), Perpetuum.Players (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), Delete(), Get(), GetAll(), GetAllByDockingBase(), GetAllByCharacter(), Update() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, if(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoForArtifact(), GenerateFakeInfoForFetch(), GenerateFakeInfoWithSearchOriginAndRandom(), foreach(), PickClosestTerminalForProduction() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, foreach(), Init(), CreateFromRecord(), LoadZoneTargets(), GetRunningMissionsSql() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, foreach(), BuildMaterialLists(), catch(), ActivityTypeOption(), ScoringModeOption(), ObjectiveFilterOption(), IsCategoryMatch() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, if(), LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveConfigRow(), Initialize(), foreach() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), AddToFinishedMissions(), GetSuccessfullyFinishedMissions(), if(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, ResetFinishedMissionsOnServer() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, UnusedLanguages(), while(), TryAddKey(), InvalidOperationException(), Load(), Perpetuum.AdminTool.Translations, RemoveRow() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, Perpetuum.Zones, DrawBlockingByDefinition(), DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit(), DrawEnvironmentForDecor(), CleanEnvironmentByUnit(), CleanBlockingByDefinition() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, RefreshOriginalFromCurrent(), EntityDefaultRow(), OnIsQueuedChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Entities (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Factory(), catch(), if(), Flush(), while(), foreach() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnNpcCreated(), RemoveMember(), LootGenerator(), Flock(), AddMember(), Log(), if() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, if(), Perpetuum.RequestHandlers.Socials, SocialConfirmPendingFriendRequest, PerpetuumException(), switch(), using() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, MainWindow(), catch(), InitializeComponent(), Close(), OnOpenSettingsClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, SparkActivator(), PerpetuumException(), if(), Activate(), ExtensionPointActivator(), CreditActivator() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, Perpetuum.Zones, ToString(), ZoneConfigurationReader(), ToDictionary(), IZoneConfigurationReader, foreach() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, using(), ZoneTicket(), TryDecrypt(), GetCharacterFromEncryptedTicket(), Encrypt(), CreateAndEncryptFor() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), Perpetuum.RequestHandlers.FittingPreset, CorporationFittingPresetRepository(), GetFittingPresetRepository(), CharacterFittingPresetRepository(), HandleRequest() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, foreach(), ZoneSectorList(), LoadAll(), if(), Perpetuum.RequestHandlers, ToDictionary() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ToString(), OnSpawned(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, ResetDynamicDespawnTimer(), OnUpdate(), OnFlockAdded() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), LoadFromClone(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, foreach(), AddAggModRow() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, HandleRequest(), Perpetuum.RequestHandlers.Zone, SetRadiusOnTeleports(), foreach(), if() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, Perpetuum, return(), switch(), if(), GetFormula(), AggregateFieldExtensions() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Get(), Delete(), Insert() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, GetUnit(), AddUnit(), GetPlayer(), Enter(), Perpetuum.Zones, SetGang() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, GetAll(), CreateTeleportDescriptionFromRecord(), Perpetuum.Zones.Teleporting, in(), Insert(), UpdateActive() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, GetNodes(), GetItems(), for(), Remove(), QuadTreeNode(), TryAdd() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, foreach(), catch(), using(), OnUpdate(), Perpetuum.Zones.RemoteControl, Save(), OnBeforeRemovedFromZone() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonPackageItem, SeasonObjective, SeasonTier, SeasonCharacterPoints, Perpetuum.Services.Seasons, SeasonActivityRate (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, if(), AddRelicToZone(), DoGetRelicListDictionary(), foreach(), UpdateRelics(), while(), using() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostile(), EnergyStateFactory(), Enter(), if(), ActiveCoreState(), WarmUpCoreState(), PBSTurret() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), Perpetuum.Robots, InitProperties(), CheckPowerGridForModule(), CamouflageBonus(), CheckCpuForModule(), CamouflageUpdate() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, catch(), BackgroundProcess(), MarketModifyOrder(), HandleRequest(), using(), if() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnAction(), UnitVisibility(), Perpetuum.Modules, OnError(), ModifyValueByReactorRadiation(), AddProperty(), AcceptVisitor() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems(), using(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, WeatherService(), if(), StrongholdPlayerStateManager(), WeatherEventListener(), Load(), Perpetuum.Bootstrapper.Modules (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), GetArtifactInfo(), DeleteArtifactsByMissionGuid(), DeleteArtifact(), ArtifactRepository(), InsertArtifact() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): Entity.cs, Entity(), BaseInfoToDictionary(), if(), OnRollbackTransaction(), OnPropertyChanged(), OnCompletedTransaction(), OnEnlistTransaction() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), LoadAllAsync(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository(), ToIntArray(), ToInt() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), return(), LoadByProductionId(), SetRounds(), if(), CreateFromRecord(), CalculateDecalibrationPenalty() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, OnOrphanedStateChanged(), SetToDeconstruct(), SendNodeUpdate(), SetOnlineStatus(), SendAttackAlert(), OnConstructionLevelChanged(), ForceDeconstruct() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, GetOrLoadRobotForCharacter(), GetRobot(), LoadRobot(), IsSelected(), RobotHelper(), LoadRobotOrThrow() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), OnPreviewKeyDown(), Perpetuum.AdminTool.Views, PickCalibrationCategory_Click(), PickCategoryMain_Click(), PickAttributeMain_Click(), NewItemDialog() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendInt(), AppendByte(), AppendGuid(), AppendByteArray(), if(), for(), BinaryStream() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, if(), Perpetuum.Zones.Effects, OnRemoved(), OnTick(), SetCorporationEid(), SetupEffect() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, return(), SetParameters(), Timeout(), using(), Perpetuum.Data, ExecuteSingleRow(), CommandText() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4(), Decrypt(), for(), Encrypt(), Perpetuum, lock() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamBuilder(), Beam(), Perpetuum.Zones.Beams, NewBuilder(), if(), Dispose() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), Stop(), Update(), Perpetuum.Services.EventServices, AttachListener(), OnMessageReceived(), Log() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, OnSpawning(), CheckState(), GetNextWave(), FindSpawnPosition(), GetActiveReinforcments(), ExpireWave(), CheckReinforcements() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ToDictionary(), OnUpdateToDb(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction(), OnLoadFromDb(), OnInsertToDb(), GetDebugInfo() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Read(), ReadLock(), TimeoutException(), Perpetuum.Threading, if(), Write() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, if(), Perpetuum.Zones.Terrains.Materials.Plants, GetWinnerPlantTypeBasedOnFertility(), GetPlantRule(), for(), GetPlantInfoForClient() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), OnError(), RemoteSensorBoosterModule(), SetupEffect(), OnApplyingEffect(), Perpetuum.Modules.EffectModules (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, if(), Delete(), GetAll(), foreach(), UserZoneUnitRepository(), Update() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), using(), PackItems(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, foreach(), ContainerMover, HandleRequest(), ContainerFinder(), Perpetuum.RequestHandlers, using() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), Get(), Perpetuum.Accounting.Characters, GetAllByAccount(), GetAll(), NotImplementedException() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), FROM(), Perpetuum.Tests.Integration.Content, foreach(), if(), Invariant(), ContentInvariantTests (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Remove(), Set(), ToGenxyString(), return(), Perpetuum.EntityFramework, EntityDynamicProperties, Contains() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), Ban(), ChannelBanRepository, GetBannedCharacters(), UnBan(), UnBanAll() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), PBSHighwayNode(), Enter(), EnergyStateFactory(), if(), ActiveEnergyState(), foreach() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), GetSlimInfo(), if(), GenerateMissionFromRecord(), LoadIssuer(), InitIssuer(), ArgumentOutOfRangeException() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, CreateRelicLootFromRecord(), GetRelicLoots(), Perpetuum.Services.Relics, HasValidLoots(), RelicLootReader, IRelicLoot, foreach() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUpdate(), UpdateUnitVisibility(), OnUnitsFound(), Perpetuum.Zones.LandMines, IsInRangeOf3D(), AcceptVisitor(), GetNoticedUnits() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), IHaveStandingLimit, PBSStandingController(), if(), Perpetuum.Zones.PBS, IStandingController (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Start(), Update(), RecalculatePricesAndRenewOrdersAsync(), Stop(), ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetupMessageSender(), MessageBuilder(), SetCommand(), if(), SetData(), ToCorporation(), WithError() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CreateReportData(), CombatLogSaver(), Save(), SaveParticipantsToDb(), Perpetuum.Zones.CombatLogs, foreach() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), switch(), if(), CombatSummary(), Factory(), HandleCombatEvent() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildInsert(), BuildDelete(), if(), RawSqlChange(), Perpetuum.AdminTool.Editing, foreach() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), Update(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), if() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), UpdatePlayerVisibility(), UpdateUnitVisibility(), SelectOptimalLockTargetFor(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem, OnUnitVisibilityUpdated() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), BuildInsert(), foreach(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, ICharacterSocial, GetFriendSocialState(), GetFriends(), ToDictionary(), RemoveFriend() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, for(), CreateFromRecord(), if(), Redeem(), RedeemableItemInfo(), GoodiePackHandler(), RedeemDone() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), Perpetuum.AdminTool.Views, SeasonsView(), OnReloadClick(), OnLoaded(), InitializeComponent() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), if(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), foreach() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, BuildScanOneTileResultPacket(), Visit(), OnMineralScanned(), if(), using(), foreach() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker(), Perpetuum.Items, Visit(), if(), CheckExtensions(), Check() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, RemoveSelectedStat(), OnRowChanged(), Perpetuum.AdminTool.ViewModels, Save(), EntityDetailViewModel(), Discard(), AddStat() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), if(), DynamicArtifactInfo(), NonPersistentArtifactInfo(), GenerateArtifactInfo(), Perpetuum.Zones.Artifacts (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, DoTerraform(), FillBufferWithCurrentAltitude(), AcceptVisitor(), return(), VisitTerraformingOperation(), ProcessAreaHelper(), if() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Perpetuum.AdminTool.NewItem, RawSqlChange(), foreach(), Build(), AppendEntityInsert(), FormatConfigValue() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), OnUpdate(), ApplyEffect(), CheckDeploymentAndThrow(), GetTargetUnits(), foreach(), SetDespawnTime() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, HasDuplicateFields(), LoadFromClone(), AddRow(), Initialize(), foreach() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), GetDebugInfo(), PBSActiveObjectAction(), PBSCoreTransmitter(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), GetCalibrationDefaults(), if(), GetResearchLevelByDefinition() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), IdleAI(), if(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, CreateSuccessBeam(), AcceptVisitor(), CanUseAndCheckError(), SimpleSwitch, Use(), Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), LoadAllianceInfo(), GetAllianceEidByPostFix(), IsCorporationDefault(), GetIndustrialCorpByAlliance(), if(), GetAllianceEidByRace() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetTransactionType(), SetCharacter(), SetCreditBalance(), Perpetuum.Common.Loggers.Transaction, SetInvolvedCharacter(), SetCreditChange(), Build() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Update(), GetRelicListDictionary(), IRelicManager, Start(), Stop(), Perpetuum.Services.Relics (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), SetData(), Create(), Perpetuum, PerpetuumException(), if() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), GetApplicationsByCharacter(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplications(), foreach() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), GetAll(), Channel(), ChannelRepository(), Perpetuum.Services.Channels, Delete() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, HandleRequest(), return(), ZoneSmooth, foreach(), Perpetuum.RequestHandlers.Zone, if() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), Perpetuum.Zones.Artifacts.Scanners, SpawnNpcs(), if(), foreach(), CreateLoots() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, catch(), AutoMarketConfigViewModel(), LoadAsync(), QueueSave(), Perpetuum.AdminTool.ViewModels, foreach() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Perpetuum.Timers, Reset(), Update(), IntervalTimer(), if(), action() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), Lock(), Cancel(), Perpetuum.Zones.Locking.Locks, LockEventHandler(), Start(), AcceptVisitor() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, IsBeamPublic(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), AcceptVisitor(), if() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), IsEmpty(), FromObject(), FromDictionary(), Perpetuum.GenXY, GetHashCode(), ToString() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), IsExistingIndex(), foreach(), Perpetuum.Services.MissionEngine.Missions, CoinQuantity(), LoadIssuer(), AcceptVisitor() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, EnsureLock(), if(), foreach(), BuildPath(), UpdateMovement(), SupportAI(), while() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, EnqueuePlayer(), Perpetuum.Zones, RemovePlayer(), LoadPlayerAndSendReply(), SendReplyCommand(), GetQueueInfoDictionary() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), if(), CreateFrom(), Perpetuum.Robots.Fitting, ModuleInfo(), FittingPreset() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Load(), TerrainsModule, switch(), Perpetuum.Bootstrapper.Modules, if(), ArgumentOutOfRangeException() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), CreateLogEventFromRecord(), if(), Perpetuum.Services.TechTree, GetAll(), GetLogEventRecords() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnIsInDetailChanged(), OnShowPackagesChanged(), SeasonsViewModel(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, if(), foreach() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, catch(), CanRefreshNow(), AutoMarketViewModel(), RefreshNow(), Perpetuum.AdminTool.ViewModels, LoadAsync() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, OnNext(), IEventProcessor, OnError(), OnCompleted(), NotImplementedException() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, ApplyEffect(), GetTargetUnits(), Perpetuum.Zones.FieldEffectGenerators, foreach(), SetDespawnTime(), OnUpdate(), OnEnterZone() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneMiningAmount(), ModifyDroneDamage(), Perpetuum.Items.Ammos, ModifyDroneHarvestingAmount(), ModifyDroneRemoteRepairAmount(), Initialize(), AcceptVisitor() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), AdministerDelivery(), foreach(), catch(), using(), TransportAssignment(), SendCommandWithTransportAssignmentsAndContainer() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSResearchLabEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSReprocessEnablerNode (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnDoubleClick(), CategoryFlagsPickerWindow(), InitializeComponent(), OnCancelClick(), if(), Perpetuum.AdminTool.Views (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), Buy(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Perpetuum.Services.ItemShop, ItemShopEntry(), IsInOperationRange() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnUnitScaleChanged(), GetEffectiveRateLabel(), OnPointsPerUnitChanged(), OnActivityTypeChanged(), if() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateMemberRole(), InsertMember(), Perpetuum.Groups.Gangs, UpdateLeader(), GetGangIDByMember(), IGangRepository (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, catch(), PBSMakeConnection, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, RunAction(), GenerateNewNode(), foreach(), if(), AddNode(), GetNodesByArea(), TryGetNode() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, EffectTargetSelector(), AuraEffect, OnRemoved(), ToString(), Perpetuum.Zones.Effects, OnTick(), foreach() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, SetValue(), OnPropertyChanging(), OnPropertyChanged(), Update(), NullProperty(), CalculateValue(), if() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, GetProperties(), OnAction(), UpdateAllProperties(), Perpetuum.Modules.EffectModules, if(), CreateEffect() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), for(), Gate(), if(), DeleteAndCleanUp(), HasAccess(), using() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, CheckAccuracy(), AcceptVisitor(), CalculateValue(), ApplyEffectModifiers(), UpdateProperty(), switch(), Perpetuum.Modules.Weapons (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest(), if(), MarketAddCategory() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, Perpetuum.Zones.Terrains.Materials, CreateFromDbDataRecord(), if(), GenerateRareMaterials(), foreach(), RareMaterialInfo() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, foreach(), Init(), GetAll(), Get(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), Perpetuum.Services.Relay, Stop(), Start(), RefreshQueue(), foreach(), catch() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllMajorExtensions(), GetAllCorporationExtensions(), foreach(), GetRobotComponentExtensionBonus(), GetAllSparkExtensions(), GetAllSchoolExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), using(), PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), HandleRequest(), Perpetuum.RequestHandlers.Sparks (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, GetFlockOrThrow(), MembersCount(), GetMembers(), GetFlock(), foreach() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Perpetuum.Threading.Process, AsyncProcess(), if(), catch(), while(), Update() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, NpcChatEcho(), if(), HandleMessage(), ChatEcho(), DirectMessenger(), using() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), Perpetuum.Accounting.Characters, SetBalance(), OnCommited(), OnBalanceUpdating(), GetBalance() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, if(), GetTrade(), ClearTrade(), lock(), Perpetuum.Services.Trading (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, IsSkipped(), EffectiveAmount(), ProductionComponent(), ProductionLiveComponent, ToDictionary(), switch() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreatePassableBitmap(), SaveBitmapHelper(), if(), CreateBitmap(), Perpetuum.Zones, SaveBitmap() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, ComputeBulkChanges(), RawSqlChange(), foreach(), Perpetuum.AdminTool.Editing, if(), BuildDelete() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, AcceptVisitor(), Perpetuum.Containers, PublicContainer, if(), return(), CreateWithRandomEID() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb(), GetRegisteredMembers(), Perpetuum.Zones.ProximityProbes, DeleteRegisteredMembers(), ClearMembersFromSql() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, EffectHelper(), GetEffectInfo(), Perpetuum.Zones.Effects, GetEffectDefaultModifiersDictionary(), GetEffectDefaultModifiers(), GetEffectInfosDictionary() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileStrongholdTeleport(), GetTeleportDescription(), using(), HandleRequest(), GetTeleport(), Perpetuum.RequestHandlers.Zone, VisitMobileWorldTeleport() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), CreateItemRequestHandler(), if(), HandleRequest(), GetTargetContainer(), CreateItem() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, LookupCache, foreach(), RefreshEntitiesAsync(), RefreshTemplatesAsync(), while(), RefreshAllAsync() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, catch(), ToSha1(), if(), Perpetuum.AdminTool.Data, AuthOutcome, Authenticator() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), BuildDelete(), BuildInsert(), ComputeBulkChanges() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsConfigMissionAvailable(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsCollectorAvailable(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), OnAction(), Perpetuum.Modules, if(), OnError(), OnRepair() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, foreach(), ClearConcreteCircle(), action(), CreateGarden(), ClearPlantsCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, if(), EffectToken(), Equals(), GetHashCode(), NewToken(), Perpetuum.Zones.Effects (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, AddProperty(), CalculateValue(), if(), DecayChanceProperty(), SimulateFitting(), PowerGridProperty(), foreach() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), ToString(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), DeactivatePresence() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, if(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Seasons, SeasonSnapshot (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Stop(), Perpetuum.Services.EventServices, GetTimeRemained(), SetEvent(), GetBonus(), EndEvent(), Start() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, OnIsLoadingChanged(), foreach(), Perpetuum.AdminTool.ViewModels, EconomySinkEffectivenessViewModel(), RefreshAsync(), CanRefresh() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionToVector(), DirectionTo(), Perpetuum, DistanceFromLineSegment(), TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), Vector2() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, WriteLog(), PruneInactiveHostiles(), CoveringAI(), if(), foreach(), BuildPath(), while() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), ToDictionary(), SaveToDb(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), if() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SendStandingDataChangedToHosts(), foreach(), GetOrAddStandingHolder(), OnStandingUpdated(), if(), StandingsHolder(), SetStanding() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, NpcDeathLogEvent, if(), GetHistory(), Write(), WriteLogEventToDb(), PlayerDeathLogger() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, AddMember(), WriteSessionToSql(), GetQueryDictionary(), Factory(), Perpetuum.Services.ProductionEngine, ReprocessSession() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), if(), using(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned, foreach() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToDictionary(), ToScanResult(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), if(), Create() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), UnBanAll(), Perpetuum.Services.Channels, IChannelBanRepository, IsBanned(), Ban() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SapAttackerPresence(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), ToString() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, ClearAllConcrete(), return(), SetFlags(), TerrainControlInfo, Perpetuum.Zones.Terrains, Equals() (+1 more)

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, Init(), for(), if(), foreach(), ProcessStuff(), ProcessEnquedAreas(), PBSHighwayHandler()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, if(), Clear(), Get(), CharacterExtensions()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, foreach(), CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), InterzonePresenceConfigReader

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), IsBlocking(), if(), Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), PlantPhase

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): Effect.cs, ApplyTo(), AppendToStream(), OnTick(), EffectEventHandler(), EffectFactory(), Update(), Perpetuum.Zones.Effects

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadPlantRulesWithOverrides(), if(), foreach(), LoadRuleByName()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Update(), Visit(), TryActiveModule()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), AddPresenceRowWindow(), foreach(), InitializeComponent(), OnAddClick()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, RobotTemplateRelationsView(), while(), Perpetuum.AdminTool.Views, OnAddClick(), OnReloadClick(), OnSaveClick(), InitializeComponent()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddResearchCost(), AddTechTreeRow(), Initialize(), AddEnablerExtension(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), AcceptVisitor(), OnEnterZone(), AddLock(), Perpetuum.Zones.NpcSystem, OnUpdate(), OnUnitTileChanged()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), using(), if(), GangLeave(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, foreach(), HandleRequest(), if(), using(), RedeemableItemRedeem(), Perpetuum.RequestHandlers

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToString(), Update(), Perpetuum.Zones.NpcSystem.Flocks, GetNextSpawnTime(), OnMemberDead(), GetRespawnTime(), ToDictionary()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), Entry(), Describe(), CategoryFlagsCatalog(), if(), Perpetuum.AdminTool.Entities

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), SearchForMissionOwnerAndSubmitKill(), if(), EnqueueKill(), IsHostile(), IsWalkable(), Npc()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Markets, MarketInsertAverageForCF()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), using(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), lock(), if(), DequeueAccountInfo(), while(), SendQueueInfoToWaitingClients(), SignInInfo()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, using(), StackItems, CheckContainerType(), CheckFieldTerminalRange(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, OnPresenceExpired(), GetPresences(), LoadAll(), Factory(), Update(), _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), UpdateLoop(), Start(), AddProcess(), RemoveProcess(), Perpetuum.Threading.Process, Stop()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), foreach(), Empty(), ArgumentException(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), Perpetuum, IsNullOrEmpty(), default(), action(), for(), return()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), IncrementPlayerScore(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), NpcSafeSpawnPointsRepository(), Add(), GetAll(), Delete()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TryInvokeStrategy(), TargetPoorestTile(), IndustrialTargetSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), TargetRandomTile()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), DoHarvesting(), AcceptVisitor(), RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), Get(), RemoveFromCache(), GetAnyInfoDictionary(), FlushCache(), LoadCorporateInfo(), Perpetuum.Groups.Corporations

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), NpcLootSnapshot, Perpetuum.AdminTool.Loot

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, BlockingInfo(), HasFlags(), Equals(), return()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CreateCorporationHangarStorage(), using(), PerpetuumException()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader(), GetAll(), catch(), CreateUnit(), if()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, MissionStartForRequest(), StartAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartMission(), AdminMissionStartByRequest(), while(), using()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), ReloadItems(), AcceptVisitor(), AddItem(), Perpetuum.Robots, RobotInventory, RelocateItem()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, Load(), RemoveSelected(), TryAddLanguage(), TranslationsViewModel(), TryAddKey()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockSnapshot, FlockRow(), CreateNew(), ApplySnapshot()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementsRepository, CreateOreNPCSpawn(), NpcReinforcements()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), CreateASICoin(), if(), Perpetuum.Services.ItemShop, AddInfoToDictionary(), PerpetuumException(), CreateTMCoin()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, TakeDamage(), Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), CalculateKersValue(), foreach(), ProcessFirstDamage(), while()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, PerpetuumException(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneDecorDelete, using()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), ItemShopBuy, PerpetuumException(), using()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), AddSafeSpawnPoint(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 778 - "Entity (Community 778)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), IWeatherService, SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), InitializeComponent(), foreach(), AddFlockRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), Visit(), GetSolvableRandomMissionsAtLocation(), if(), GetRaceSpecificCoinDefinition(), MissionLocation(), PerpetuumException()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, lock(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Update(), Reset(), Extend(), Perpetuum.Timers, TimeTracker()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVolunteerForCeo(), if(), using(), PerpetuumException()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), Perpetuum.AdminTool.Common, ConvertBack(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Convert()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, PerpetuumException(), HandleRequest(), MixValues(), Perpetuum.RequestHandlers.Zone, ZoneDrawRamp, using(), RampSample

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), if(), InitializeComponent(), OnOkClick()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleportAsync(), DoTeleport(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, if()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, if(), GangKick(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), return(), Perpetuum.Zones.Training, GetTrainingCorporation(), if(), AcceptVisitor()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitTerrainLock(), VisitUnitLock(), VisitLock()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnReloadClick(), NpcLootView(), InitializeComponent(), OnAddClick(), OnSaveClick()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), if(), Create(), AcceptVisitor(), Perpetuum.Containers, InfiniteBoxContainer

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddLanguageWindow(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, SendBeamsToPlayer(), Perpetuum.Zones, foreach(), builderAction(), CreateAlignedDebugBeam(), for(), CreateSingleBeamToPositions()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), Perpetuum.Services.Channels, HasRole(), ChannelMember(), WithRole(), ToString()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnUpdate(), IRoamingPresence, OnSpawned(), Log(), RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), if(), MatchesFilter(), AddAutoMarketItemViewModel(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddSetMemberWindow(), InitializeComponent(), if(), OnCancelClick()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, Stop(), SessionManager(), OnSessionAdded(), GetByCharacter(), if(), Add(), GetByAccount()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, GateSetName, HandleRequest(), if(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), if(), Log(), PerpetuumException(), CheckTargetConsistency(), switch(), SetTargetPosition_ConfigTarget()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), Factory(), AddKeys(), DeliveryHelper(), if()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Rollback(), Commit(), Perpetuum.Data, GetValue(), Prepare(), SetValue(), Transactional

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), Perpetuum, IsInRange(), if(), for(), GetAngle()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Exit(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), SelectPrimaryTarget(), Enter(), Update(), ToActiveAI()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), ToCharacters(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendPacket()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, catch(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor(), using(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, PriorityQueue(), Enqueue(), Perpetuum.Collections, if(), while(), TryDequeue()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, using(), if(), ActivityEvent(), HandleRequest(), MarketBuyItem()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), foreach(), CheckArguments(), Command(), Perpetuum, ToString()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), Update(), Perpetuum.Threading.Process, Create(), AnonymousProcess(), Start()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AcceptVisitor(), AddProperty(), if(), TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, if(), EnergyDispersionEventArgs(), EnergyDispersionModule(), AddProperty(), ModifyValueByReactorRadiation()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Update(), if(), HunterSelfDestructAI(), Enter(), RepathToTarget(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), GetCommands(), CommandsModule, foreach(), typeof(), Perpetuum.Bootstrapper.Modules

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAll(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), Get(), GetAllByAccount()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), if(), CalculateValue(), SpeedMaxProperty(), switch(), Perpetuum.Units.ItemProperties

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CanUseAndCheckError(), CreateInteractionBeam(), CheckErrorAndOmitSwitchActive(), MissionSwitch()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetComponentsFromRunningTargets(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), ToDictionary(), ToString(), SetTargetDefinition()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, return(), SendInsuranceListToCharacter(), DeleteInsurance(), DeleteAndInform(), InsuranceHelper(), if(), IsInsured()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), Load(), NpcsModule, if(), Perpetuum.Bootstrapper.Modules, switch()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CharacterCleaner(), CleanUp(), if(), MissionForceAbort(), ProductionAbort()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), WeightInfo(), LotteryItem(), AcceptVisitor(), if(), Perpetuum.Items

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, foreach(), DeleteTreeButNotRoot(), ForceUpdate(), DeleteTree(), Perpetuum.EntityFramework, LoadOrThrow()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, SessionDiagnosticsTests, Perpetuum.Tests.Unit, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), OnModuleUse()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, AddVolunteer(), GetVolunteer(), ClearVolunteer(), catch(), using(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, ScanItems(), UnitScannerModule, Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), BuildScanResultPacket(), foreach(), if()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), catch(), DoTeleportAsync(), TeleportWithinZone(), if(), Perpetuum.Zones.Teleporting.Strategies

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), if(), DisplayException(), catch(), foreach(), Perpetuum.Server

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), TechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ToBool_is_true_only_above_zero(), ValueTypeExtensionsTests, Perpetuum.Tests.Unit, Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), Min_returns_the_lower_of_the_two()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, if(), BuildAndAddToZone(), SetOutpost(), PopRelic(), SAPRelic

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), SubAmount(), Perpetuum.Common, CentralBank, ICentralBank, AddAmount()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GenerateArtifacts(), FindArtifactPosition(), foreach(), Perpetuum.Zones.Artifacts.Generators, while(), GetNextArtifactType(), HasArtifacts()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), Save(), BuildSnapshot(), ConnectionSettingsViewModel(), Perpetuum.AdminTool.ViewModels, TestAsync()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithOptimalRange(), WithExplosionRadius(), if(), WithDamage(), WithAttacker(), WithFalloff()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, if(), Find(), FindPositionWithinIsland(), while(), RandomPassablePositionFinder()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceSnapshot, PresenceRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationVoteCast, HandleRequest(), PerpetuumException(), using()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, GetInfos(), GetGenerators(), Generate(), ILootGenerator

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), ChangeModule(), EquipModule(), if(), foreach(), return(), IsRobotNotAllowed()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), AcceptVisitor(), AddProperty(), SetupEffect(), MineDetectorModule(), Perpetuum.Modules.EffectModules

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), return(), IsInRange(), Clamp(), if(), IsApproximatelyEqual(), IsZero()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, if(), Equals(), ExtensionBonus(), GetHashCode(), ToDictionary()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), foreach(), GetMaterialMultiplier()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToDictionary(), ToPacket(), ToString(), ToItem()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Start()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), EconomyInsuranceRepository(), LoadPricesAsync(), LoadConfigAsync(), Perpetuum.AdminTool.Economy, while()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), BitItem(), AttributeFlagsPickerViewModel(), ComposeValue(), if()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, Perpetuum.AdminTool.NewItem, LoadFromClone(), OnCategoryFlagsChanged(), BasicPanelViewModel(), OnDefinitionNameChanged(), SuggestName(), SuggestDescriptionToken()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), if(), AcceptVisitor(), GetByName(), Perpetuum.Containers.SystemContainers

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, using(), SparkTeleportSet(), HandleRequest()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, using(), KioskSubmitItem, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, if(), foreach(), ExtensionRevert, HandleRequest(), using()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), return()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, _action(), if(), CreateWithRandom(), Update(), TimerAction()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), SetStart(), Perpetuum.Timers, Reset(), TimeKeeper(), Start()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), AutoMarketOrdersViewModel(), OnIsLoadingChanged(), OnCategoryFilterChanged(), Translate(), RefreshAsync()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), var(), Perpetuum.AdminTool.Export, PartRef(), ExportAsync(), ParsePartIds(), return()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, DecorDescription, FindQuaternionRotation(), FindQuaternionRotationAndMirror(), GetHomogeneousPosition(), GetServerPosition(), ToDictionary()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, switch(), LoginViewModel(), Cancel(), LoginAsync(), OpenSettings()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), AcceptVisitor(), AddItem(), PerpetuumException(), Perpetuum.Containers

### Community 747 - "Entity (Community 747)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), Stop(), Start(), foreach(), catch(), Perpetuum.Accounting, using()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, InitSelector(), if(), Update(), SentryTurretCombatAI(), TryPriorityStrategy()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Perpetuum.Tests.Regression, Issue033EmptyFlockTests(), Invoke(), PresenceWithNoFlocks()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), Perpetuum.Containers, in(), ClearLog(), ContainerLogEntry, LogsToDictionary(), and()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, SetValue(), OnAltitudeUpdated(), if(), OnAltitudeAreaUpdated(), CalculateSlope(), return(), Perpetuum.Zones.Terrains

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), while(), Perpetuum.AdminTool.Packages, MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), AddAutoMarketItemWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Insert(), foreach(), Get(), PerpetuumException(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), if(), AddSetThresholdViewModel(), OnFilterTextChanged()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), catch(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), CanRefresh(), var()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadZoneSpawnPicksAsync(), PresenceRepository(), PresenceLoad

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), AddEffectModifier(), CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, OptimalRangeProperty()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseGrowthState(), GrowthState(), for(), GrowSpawnState(), if(), NPCBaseSpawnState()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), Perpetuum, IsAny(), IsAdminOrGm(), IsAnyPrivilegeSet(), switch()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangSetLeader(), PerpetuumException(), using()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): Robot.cs, if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), StopAllModules(), InitComponents(), ResetTimer()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetLock(), if(), CombatDroneAI(), BuildPath(), UpdatePrimaryTarget(), while(), SetPrimaryUpdateDelay()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GameTimeInfo(), FromTime(), FromCurrentTime(), Perpetuum.Services.Daytime, if(), GetDayState()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Update(), WriteRobotPrices(), MarketRobotPriceWriter(), if(), foreach(), Perpetuum.Services.MarketEngine

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), OnCommited(), GetBalance(), CorporationWallet(), OnBalanceUpdating(), Perpetuum.Groups.Corporations

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), if(), switch(), TeleportPlayerValidator(), VisitTeleport(), VisitMobileTeleport(), ValidatePlayer()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Perpetuum.Services.Sparks, DeleteRelatedExtensions(), foreach(), Spark, ToDictionary(), SetRelatedExtensions()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone, if(), for(), HandleRequest()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), if(), foreach(), GenerateNoise(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), SetArea(), Perpetuum.Zones.Terrains, ILayer, GetValue(), GetArea()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), CreateArtifactFromRecord(), GetArtifactLoots(), GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), Perpetuum.Zones.Teleporting, GetDestinationZones(), GetAll(), foreach(), IMobileTeleportToZoneMap

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, NotImplementedException(), GetAll(), Get(), CachedReadOnlyRepository(), Remove(), Perpetuum

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpot(), MissionSpotStat(), if(), foreach(), GetRandomPointSpotsFromTargets(), GenerateMissionSpotsFromPositions(), GetTerminalPositionsFromZone()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), Perpetuum.Services.ProductionEngine, ProductionCost

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, using(), Visit(), foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), Perpetuum.Zones.Scanning.Scanners

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Factory(), GetHistory(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers, SetMemberRole(), WriteLogEventToDb()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), Perpetuum.RequestHandlers.TechTree, if(), HandleRequest(), foreach(), TechTreeDonate()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), InsurancePayOut(), if(), InsuranceDescription, Perpetuum.Services.Insurance, ToString()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, Log(), Format(), GetHistory(), MarketTaxChangeLogger(), LogEventFormatter()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), UnitVisibility(), Perpetuum.Units, if(), GetLineOfSight(), ExpiringLosHolder()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), AcceptVisitor(), BlurTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), if()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, ApplySnapshot(), RobotTemplateRelationRow(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, RobotTemplateRelationSnapshot

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), Perpetuum.Services.Sessions, Start(), SessionCountWriter(), Update(), WriteSessionCountToDb()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), HandleRequest(), FittingPresetApply(), foreach(), Perpetuum.RequestHandlers.FittingPreset, if()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), PerpetuumException(), if(), HandleRequest(), GangSetRole(), Perpetuum.RequestHandlers.Gangs

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), InitializeComponent(), Close(), if(), Perpetuum.AdminTool.Views, OnFinishOrNextClick()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, if(), catch(), CheckTradersAndThrowIfFailed(), HandleRequest(), TradeBegin(), Perpetuum.RequestHandlers.Trades

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), foreach(), GetFriends(), Perpetuum.Services.Social, GetFriendSocialState(), ToDictionary(), SetFriendSocialState()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, AutoMarketRawMaterialsViewModel(), OnIsLoadingChanged(), catch(), CanRefresh(), foreach(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, CollectCoreConsumption(), foreach(), GetTargetUnits(), OnApplyEffect(), OnPropertyChanged()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, HandleRequest(), if(), foreach(), using(), Perpetuum.RequestHandlers, MineralScanResultMove

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, if(), GetAll(), CreateMtProductFromRecord(), Get(), Perpetuum.Accounting, MtProductRepository

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, RandomMovement(), if(), Update(), Start(), SelectRandomDirection()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), DoDecay(), if(), OnUpdate(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), IChannelRepository, Delete(), GetAll(), Update(), Perpetuum.Services.Channels

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, TargetBlinderModule(), if(), AcceptVisitor(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 621 - "Entity (Community 621)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), if(), CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfoLocally(), EnqueueMissionEventInfo(), MissionHandler()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, LoadItemAndResearchKit(), if(), EndResearch(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), return(), PerpetuumException()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Perpetuum.Network, ITcpConnection, Disconnect(), Send(), Receive()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Update(), Stop(), Start(), StaleOnlineFlagCensus(), Perpetuum.Services.Sessions, Report()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterSelfDestructAI(), ToHunterRetreatAI(), ToHunterPatrolAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), ApplySetEffect(), foreach(), Update(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, CorporationRentHangar(), HandleRequest(), if(), PerpetuumException(), using()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), GetMissionLog(), HandleRequest(), MissionLogList

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), using(), if(), HandleRequest(), GangDelete(), Perpetuum.RequestHandlers.Gangs

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, EntitiesModule, foreach(), Load(), InitItems(), Perpetuum.Bootstrapper.Modules, NamedParameter()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AddOrRefreshExisting(), AwardPseudoThreats(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, GetAllActivePresences(), GetNextPresence(), GetActivePresence(), INpcPresences, HasActivePresence()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, EffectBuilder(), Build(), foreach(), WithDuration(), if(), WithOwner(), WithPropertyModifier()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, if(), GetAll(), CreateRobotTemplateFromRecord(), Get(), Perpetuum.Items.Templates

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, public(), DiscordPinStateRepository, Perpetuum.Services.EventServices, if(), Upsert(), return()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, if(), HandleRequest(), foreach(), ReturnCorporationOwnderItems(), using(), Perpetuum.RequestHandlers

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), Equals(), AcceptVisitor(), UnitLock(), Perpetuum.Zones.Locking.Locks, ToString()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), if(), AddSetThresholdWindow(), InitializeComponent(), OnCancelClick()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), HandleRequest(), DockAll(), catch(), foreach(), Perpetuum.RequestHandlers

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsMineral(), MissionTargetRewardCalculator(), PayAsArtifact(), Log(), if(), PayReward(), PayQuantityAndReward()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnTick(), Perpetuum.Zones.Effects, OnRemoved(), if(), GetTargets(), GangEffect

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZonePutPlant, PerpetuumException(), using()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), switch(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), SetupEffect(), SetRenewRequired(), Unequip()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Remove(), Perpetuum.AdminTool.ViewModels, AddItem(), LoadAsync(), catch(), AutoMarketTradeListViewModel(), QueueSave()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, foreach(), EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), Compute(), if(), Perpetuum.Robots.EquipmentSets

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, if(), catch(), AcceptSocketCallback(), Perpetuum.Network, Start(), ListenerHelper()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), if(), AcceptVisitor(), DoExtractMinerals(), Perpetuum.Modules, OnAction()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Perpetuum.Containers.SystemContainers, MoveToTrash(), Get(), IsItemTrashed(), Trashcan, return()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), Perpetuum.Zones.Teleporting, IsValid(), if(), GetRandomTargetPosition(), TeleportDescription

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogFormatter, ChatLogEvent(), Format(), LogMessage(), Perpetuum.Common.Loggers

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, CalculateValue(), if(), foreach(), UnitProperty(), Perpetuum.Units, IsRelated()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, KillingBlowEventArgs, CombatEventArgs, DemobilizerEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors, SensorDampenerEventArgs

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Insert(), Delete(), CreateVolunteerCEOFromRecord(), Get(), Update(), NotImplementedException(), Perpetuum.Groups.Corporations

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, ProcessPathFindingQueue(), for(), EnqueuePathFinding(), Perpetuum.Services.PathFind, Update(), Start(), Stop()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), Add(), Delete(), ISafeSpawnPointsRepository

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), while(), OnQueueChanged(), if(), lock(), LoadPlayerAndSendReply(), SendReplyCommand()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), if(), Execute(), GenerateMineralNode(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), IMineralNodeRepository, Delete(), GetAll(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, if(), GetAll(), Get(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, IHighScoreService, GetHighScores(), Perpetuum.Services.HighScores, UpdateHighScore(), GetCharacterHighScores()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, CreateTerrainDataFilename(), LayerFileIO(), if(), foreach(), while(), for()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, cast(), GetAll(), if(), GetAllByPresence(), FlockConfigurationRepository(), Delete()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsBlocked(), IsPassable(), for(), if(), DamageToPlantOnArea(), ClearPlantBlocking()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, GetAllActivePresences(), if(), GetActivePresence(), HasActivePresence()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, SendAllPresetsToCharacter(), FittingPresetSave(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, for(), _flockConfigurationBuilderFactory(), DirectPresence(), CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), Identifier(), OfNullableInt(), Perpetuum.AdminTool.Editing, OfNullableLong()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), ZoneCleanBlockingByDefinition(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), if(), CategoryFlagsPickerViewModel()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), NpcDeleteSafeSpawnPoint

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), ItemShop(), UpdateGlobalPurchaseCount(), if(), CheckStanding(), GetAll()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, ZoneForceDeconstruct, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, if(), CreateUnlockedSparkFromRecord(), SparkHelper(), SetSparkState(), CreateSparksListMessage(), UnlockSpark()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), WithStrategy()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, if(), DefaultZoneUnitReader(), GetAll(), foreach(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), The_census_takes_a_reading_as_soon_as_it_starts(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, Perpetuum.Host, OnStateChanged(), HostStateService, catch(), if()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), HasFlag(), EntityAttributeFlags(), Perpetuum.ExportedTypes, return()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), CollectEnvironmentFromPosition(), IEnvironmentHandler, ListEnvironmentDescriptions(), Perpetuum.Zones.Environments

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), GetItems(), Factory(), Perpetuum.Services.Trading, SendFinishCommand(), TransferItems()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices(), GetGroupInfos(), GetNodes()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), foreach(), if(), ToDictionary(), DeleteAllRegistered(), CorporationDocumentConfig()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), Perpetuum.Zones.Effects, IsArmed(), Arm(), Detonate()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), if(), PopRelic(), SetAlive(), incrementLifeSpan(), using()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, Perpetuum.Zones.NpcSystem.Presences, CreatePresence(), AddPresence(), GetPresences()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), NodeUnlocked(), ITechTreeService, Perpetuum.Services.TechTree, GetUnlockedNodes()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), Perpetuum.RequestHandlers.Missions, if(), MissionDeliver(), HandleRequest()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AddProperty(), AcceptVisitor(), ArmorRepairModule(), UpdateProperty(), ArmorRepairerBaseModule(), Perpetuum.Modules

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, ArenaRelic, Perpetuum.Services.Relics.Relics, SetAlive(), if(), PopRelic()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDock, ForceDockAdmin(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetBaseEid(), CreateCollector(), GetAveragePriceByMarket(), InsertAveragePrice(), Perpetuum.Services.MarketEngine, IsVisible()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct(), Perpetuum.Zones.PBS, GetByTargetDefinition(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, using(), if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), using(), ProximityProbeRegisterSet()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, IArtifactReader, GetArtifacts(), GetArtifactLoots(), GetArtifactInfo()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, TakeTransportAssignment(), using(), HandleRequest()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), OnGangDisbanded(), Stop(), GetInvites(), Perpetuum.Groups.Gangs, foreach()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), GetAccessLevel(), IAccountRepository, Perpetuum.Accounting, Get()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, CalculateEp(), OnGathererMaterial(), GathererModule(), if(), Perpetuum.Modules

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, using(), if(), Perpetuum.RequestHandlers.Missions, MissionReset(), HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreateForTerminals(), foreach(), if()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest(), PBSSetStandingLimit

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetCommon(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), GetAllByCharacter()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSetDefenseThreshold, if(), HandleRequest(), using()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, TryCreate(), RegisterCreator(), if(), Perpetuum

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), if(), OnSpawning(), DoBeams(), CheckReinforcements(), DoSpawning()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), SendDrawFunctionFinished()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, ForceRemove(), if(), GangInviteInfo(), Update()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), ToDictionary(), Perpetuum.Services.ProductionEngine, Factory(), for(), Init()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountUnban(), if(), PerpetuumException()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), if(), Perpetuum.AdminTool.Settings, Load(), AppSettingsStore

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, AccountDelete(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), foreach(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), NpcPlaceSafeSpawnPoint, HandleRequest(), using()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, using(), Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, Perpetuum.Services.Sessions, DescribeStaleLogin(), Seconds(), DescribeCensus(), DescribeClosing()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), GetInfos(), CompositeLootGenerator(), foreach()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), RemoveInvitesByGang(), if(), foreach(), Perpetuum.Groups.Gangs

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetNpcLootInfos(), GetIntrusionLootInfos(), Perpetuum.Services.Looting, GetFlockLootInfos()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, Perpetuum.Services.ProductionEngine, OutpostResearchLab, OutpostRepair, OutpostMill, OutpostRefinery, OutpostPrototyper

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Add(), TimerList, Perpetuum.Timers, foreach(), Update()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, LoginWindow(), PwdBox_PasswordChanged(), InitializeComponent(), if()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, EconomyInsuranceView(), OnLoaded(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategyBuilder(), Create(), IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddWithStack(), AddMany(), if(), Perpetuum.Services.Looting, foreach()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, GetInvites(), RemoveInvite(), IGangInviteService, AddInvite(), Perpetuum.Groups.Gangs

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, foreach(), using(), HandleRequest(), CorporationSetMembersNeutral()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), PerpetuumException(), if(), RespecToken, Perpetuum.Items

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, OnModuleDefinitionChanged(), CategoryFlagsMask(), while(), RobotTemplateSlotViewModel(), PopulateModulePicks(), Perpetuum.AdminTool.ViewModels

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterPatrolAI(), Enter(), Update(), ToHunterSelfDestructAI()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), HandleRequest(), if(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), Perpetuum.Services.Relay, GoodiePack, for(), if()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks, if()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), AttributeFlagsPickerWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, fixed(), Update(), if(), Perpetuum.Threading, while()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, if(), Dispose(), Create(), AnonymousDisposable()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), for(), ZoneRestoreOriginalGamma, if(), Perpetuum.RequestHandlers.Zone

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, Perpetuum.Zones.Teleporting, if(), foreach(), SelectMany(), ToDictionary()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Contains(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Clear()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, if(), AccountConfirmEmail()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), IThreatManager, Clear()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, ServerWideEpBooster, Perpetuum.Items, Activate(), Initialize(), AddProperty()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetSourceZone(), SetTargetTeleport(), SetTargetZone(), TeleportDescriptionBuilder(), SetType()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), EnqueueMiningLog(), while(), Update(), Perpetuum.Zones

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, catch(), CharacterCheckNick()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), GetHashCode(), ToString(), return(), Perpetuum, IsBetween()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), catch(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef, foreach()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), if(), ZoneNpcFlockSet()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Perpetuum.PathFinders, _calculator(), Calculate(), Heuristic()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), HandleRequest(), Perpetuum.RequestHandlers, if(), switch()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnSpawned(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, foreach(), OnPresenceExpired(), if()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), Perpetuum.RequestHandlers, HandleRequest(), GetMyKillReports, return()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), FieldTerminalInfo, HandleRequest()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), if(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems(), TrainingArtifactLootGenerator()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddKeyWindow(), InitializeComponent()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), Build()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), foreach(), ZoneDrawAllDecors, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneSetRuntimeZoneEntityName

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, if(), Perpetuum.Tests.Integration.Infrastructure, OpenConnection(), InvalidOperationException(), DatabaseFixture()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, MissionStart(), HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Missions

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), SeasonDetailView(), Perpetuum.AdminTool.Views, InitializeComponent(), OnBackClick()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, CharacterGetProfiles(), foreach(), if(), HandleRequest()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, if(), ToDictionary(), AcceptVisitor()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), EnumIntConverter, Convert(), Perpetuum.AdminTool.Common, ConvertBack()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_price_recalculation_procedure_exists(), Perpetuum.Tests.Integration.Data, InsuranceQueryTests

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionFlush(), foreach(), using()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), RandomFlockSelector(), if(), foreach(), Perpetuum.Zones.NpcSystem.Presences

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, PerpetuumException(), Perpetuum.Common.Loggers, Log(), BuildCommand(), if()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory(), LoadPrices(), Perpetuum.Items, GetDefaultPrice()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, foreach(), DiscordIntegrationMessage(), LeaveChannel(), UpdateChannel(), if(), ChannelManager()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent(), AddNpcLootRowWindow()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), Perpetuum.Reactive, AnonymousObserver(), _onError(), _onCompleted()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, action(), SetHomeRange(), WithIDGenerator(), Perpetuum.Zones.NpcSystem.Flocks, FromDictionary(), Factory()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetThresholds(), GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, PackagesView(), InitializeComponent(), OnReloadClick(), if()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), GetPlayerOrThrow(), SendMessageToPlayers(), Perpetuum.Zones, ToPlayerOrGetOwnerPlayer(), GetPlayer()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), NewEntityWindow(), InitializeComponent()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Update(), Exit(), ToRetreatCombatDroneAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), TryGetValue(), Perpetuum.Collections, Contains(), Clear(), ContainsKey()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, ProductionInProgressCorporation(), HandleRequest(), if(), foreach(), Perpetuum.RequestHandlers.Production

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), using(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), AccountBan(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateLongIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator(), IntIDGenerator(), CreateIntIDGenerator()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), if(), CorporationSearch

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers, if(), HandleRequest(), PerpetuumException()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ScoringModeOption(), OnPropertyChanged(), if(), foreach(), ActivityTypeOption(), ValidateStep1()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), ConsumeAmmo(), CoreBoosterModule(), OnAction()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, if(), Perpetuum.RequestHandlers.Gangs, GangInvite(), HandleRequest(), PerpetuumException()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), Perpetuum.Items, Visit(), ItemRepairer, foreach()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, if(), RebuildPickItems(), OnPropertyChanged(), foreach(), RefreshFilter(), catch()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, foreach(), FindUnsupportedKeywords(), catch(), Perpetuum.Data, if()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Position(), ToGenxyString(), return(), Perpetuum.EntityFramework, EntityDefaultOptions()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, HighScoreService, GetHighScores(), GetCharacterHighScores(), where(), UpdateHighScore(), Perpetuum.Services.HighScores

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, ProductionRemoveFacility(), using(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), using()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, Perpetuum.RequestHandlers.Zone, KioskInfo, if(), PerpetuumException(), HandleRequest()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, foreach(), NeuralyzerModule(), OnAction(), if(), Perpetuum.Modules

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), IZoneEffectHandler, AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), using(), HandleRequest(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, GetNameByZoneId(), Perpetuum.Zones, ZoneStorage, Get(), return()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), LoadAsync(), catch(), NavigateToSeason(), NewSeason(), OnPropertyChanged()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, if(), AccountOpenCreate(), PerpetuumException()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemShopList(), PerpetuumException(), if()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), RemoveTechTreeRow(), if(), RemoveResearchCost(), foreach(), HasDuplicatePointTypes()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): LandMine.cs, if(), CheckDeploymentAndThrow(), OnDead(), UpdateVisibility(), IsDetected(), GetThis()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, if(), Perpetuum.RequestHandlers, using(), HandleRequest(), PollAnswer

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Add(), Perpetuum.AdminTool.Editing, ChangeQueue, Clear()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackers(), CreateFromRecord()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), return(), InsuraceFacility(), InsuranceBuy(), GetInsurancePrice(), foreach()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Convert(), Perpetuum.Groups.Corporations.Applications, GetAllByCharacter(), InsertToDb(), Converter, DeleteFromDb()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), using(), ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, if()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, GetProfitingOwner(), if()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), Perpetuum.RequestHandlers, PerpetuumException(), if(), HandleRequest()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), foreach(), Execute(), DbQuery(), ExecuteHelper(), if()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), ClearTrade(), AddTrade(), Perpetuum.Services.Trading, ITradeService

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarSetAccess

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), if(), Perpetuum.RequestHandlers.Socials, SocialDeleteFriend, HandleRequest()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), HandleRequest(), CorporationDocumentOpen, foreach(), Perpetuum.RequestHandlers.Corporations

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Perpetuum.Tests.Integration.Infrastructure, Writes_are_disabled_unless_explicitly_allowed(), EnvironmentDiscoveryTests, The_database_accepts_a_connection(), The_connection_string_comes_from_perpetuum_ini()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetMaxRegisteredCount(), ReloadRegistration(), GetRegisteredCharacters(), Perpetuum.Zones.PBS

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): Module.cs, foreach(), AddProperty(), ApplyRobotPropertyModifiers(), Module(), if(), OnUpdateProperty()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogger, BuildCommand(), values(), if(), Perpetuum.Groups.Corporations

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, AccountGet(), if(), HandleRequest(), PerpetuumException()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), foreach(), LoadSettingsFromFile(), if(), Perpetuum.Common

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), IntrusionSAPGetItemInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks, TerrainLock()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Visit(), BodyPullThreatHelper(), ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, if(), foreach(), GetWorldTargets(), Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), if(), InsertMember(), PerpetuumException(), GangRepository(), foreach()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.29
Nodes (7): IState.cs, _onUpdate(), _onEnter(), _onExit(), IState, Create(), Perpetuum.StateMachines

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, commandMethod(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand(), IsAdmin(), TryParseAdminCommand(), CommandDelegate()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AcceptVisitor(), OnApplyingEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), AddProperty()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Delete(), Update(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitRepository()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), IncrementNpcScore(), foreach(), OnTakeOver(), Perpetuum.Zones.Intrusion, OnDamageTaken()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), foreach(), Perpetuum.Accounting.Characters, if(), ToCharacter()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, Perpetuum.Zones, LOSResult, LineOfSight(), CylinderIntersection(), for(), GetAltitude()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, UpdateAllProperties(), Perpetuum.Modules.EffectModules, ShieldHardenerModule(), CreateEffect(), GetProperties()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint, HandleRequest()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), ExportScriptViewModel(), Perpetuum.AdminTool.Export, SaveAs(), CopyToClipboard()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, HasValue(), if(), OnPropertyChanged(), TranslationRow

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), NormalFlock(), Log(), RespawnAllDeadNpcs(), CreateMemberInZone(), if()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, using(), if()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), Perpetuum.Modules.Weapons, GetDamageBuilder(), CheckAccuracy(), FirearmWeaponModule()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, TryGetRobotFromZone(), using(), switch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, AcceptVisitor(), ModifyCycleTime(), IntrusionScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, GetEnumDictionary(), DistanceConstants, if(), foreach(), Perpetuum.Zones

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), InvulnerableEffect, if(), OnTick()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, if(), BeamBuilder(), WithTargetPosition(), WithSourcePosition(), WithPosition(), WithDuration()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), SelectAndStartRandomMission(), TriggeredMissionStart(), SelectAndStartConfigMission(), if(), GetFinishedAndLastMissions()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, CreateUnit(), DockingBaseHelper(), if(), GetAllPublicDockingBases(), return(), UnitHelper()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), Delete(), IZoneUnitRepository

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), MissionResolveInfo, if(), FromRecord(), Perpetuum.Services.MissionEngine.Missions

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), Perpetuum.AdminTool.Views, OnFirstLoaded(), InitializeComponent(), if()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), if(), foreach(), CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitTeleport()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, PresenceFlocksWindow(), OnCloseClick(), OnReloadClick()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, foreach(), HandleRequest(), ForceFactionStandings(), Perpetuum.RequestHandlers.Standings, using()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, PBSActiveObjectAction(), CoreFromEnergyWell(), FeedWithItems(), GetDebugInfo(), ToDictionary(), Perpetuum.Zones.PBS.Reactors

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, LoadAccount(), if(), SignInSteam(), PerpetuumException()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationInviteReply(), if()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor(), if(), GetKioskInfo()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), if()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), foreach()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), await(), InitializeComponent(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), if(), HandleRequest(), PBSSetTerritoryVisibility, Perpetuum.RequestHandlers.Zone.PBS

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Perpetuum.Zones.Terrains.Terraforming, AcceptVisitor(), DoTerraform(), TerrainDegradeOperation(), Prepare()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), DebugWarning(), Error(), DebugInfo(), Perpetuum.Log, Logger()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, switch(), ColoredConsoleLogger(), lock()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), HandleRequest(), if(), PerpetuumException()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor(), if(), ArmorHardenerModule

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, if(), OnFirst(), using(), ExpiringPBSDockingBase(), SendMailStatusAsync(), BuildStatusMessage()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ProximityProbeRemove

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnConfirmClick(), InitializeComponent(), ConfirmSqlWindow(), OnCancelClick()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, GetAll(), CharacterFittingPresetRepository(), Insert(), Perpetuum.Robots.Fitting, Get()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, HandleRequest(), CharacterWizardData(), Perpetuum.RequestHandlers.Characters, CreateCharacterWizardData(), LoadCwData()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, AddTemplateRelationRowWindow(), InitializeComponent(), OnAddClick(), OnCancelClick()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, EnergyStateFactory(), ActiveEnergyState(), PBSArmorRepairerNode(), WarmUpEnergyState(), if(), foreach()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests(), Clearing_stale_flags_reports_how_many_it_cleared(), Clearing_stale_flags_says_nothing_when_none_were_set(), Perpetuum.Tests.Unit, Clearing_stale_flags_only_matches_rows_that_are_actually_set()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, foreach(), PresenceFlocksViewModel()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), UpdatePlayerScores(), CheckInactivePlayers(), if(), PassiveHackingSAP(), foreach()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), CreateBossInfoFromDB(), if(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, ExecuteTerraforming(), DisplaySlopesFromBuffer(), CalculateBufferOffset(), return(), if(), FillBufferWithCurrentAltitude()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, ItemPacker, Pack(), Perpetuum.Items, foreach(), PerpetuumException(), if()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, AddGenerator(), foreach(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, CompositeArtifactGenerator()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), CheckFieldTerminalRange(), CheckCombatState(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckActiveModules()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, INpcPresence, DeactivatePresence(), SetActivePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), if(), HandleRequest(), ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AcceptVisitor(), OnAction(), Perpetuum.Modules, ModifyValueByReactorRadiation(), OnError(), AddProperty()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler(), SendRobotTemplateList()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation(), AcceptVisitor(), if()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RemoveAmmo(), if()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, CoTEffect, Perpetuum.Zones.Effects, SetCorePerTick(), OnTick(), if()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), Divide(), DivideTicks(), Min(), Max(), Perpetuum

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), DoHarvesting(), catch(), CreateBeam(), if(), Perpetuum.Modules

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), UpdatePlayerVisibility(), AcceptVisitor(), GetNoticedUnits(), Perpetuum.Zones.ProximityProbes, ProximityProbe

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AddProperty(), AcceptVisitor(), OnError(), OnAction(), ModifyValueByReactorRadiation(), Perpetuum.Modules

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), SetupEffect(), OnApplyingEffect(), AcceptVisitor(), OnError()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateSessions(), UpdatePlayerPresence(), UpdateUnits(), if(), MeasureUpdate(), foreach()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, Perpetuum, if(), using(), for(), action()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), if(), AdvanceTarget_WithQuantity(), MissionTargetInProgress(), Advance_SimpleTarget(), WriteSuccessLog()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, FindMyStructure(), foreach(), ReadMissionInProgressByRecord(), for(), if(), switch()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, while(), Update(), if(), RiftSpawnPositionFinder(), OnRiftRemovedFromZone()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes(), CachedTechTreeService(), AddInfoToDictionary()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Message(), Perpetuum, ToString(), ToBytes(), Parse()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Insert(), GetAll(), ITeleportDescriptionRepository, UpdateActive(), Perpetuum.Zones.Teleporting

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), Perpetuum.Services.Daytime, if(), OnSubscribe(), Subscribe(), GetCurrentDayTime()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), OnCreateClick(), InitializeComponent(), NewTemplateWindow(), Perpetuum.AdminTool.Views

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), NpcReinforcementSpawner(), foreach(), SpreadAggro(), if(), CleanupAllAttackers()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Packages, OnNameChanged(), OnItemCountChanged()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), if(), IsMatchingWithItem(), RandomResearchKit()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), Update(), HarvestLogEntry, EnqueueHarvestLog(), Factory(), Perpetuum.Zones

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, CalculateCorePerTick(), StealthModule()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Start(), Update(), Perpetuum.Threading.Process, Stop(), IProcess

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), EventListenerService(), PublishMessage(), catch(), lock(), if()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), Perpetuum.RequestHandlers.Characters, CharacterDelete(), if(), HandleRequest()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), GetDefinitionConfigUnits(), GetDefinitionConfigDict(), Perpetuum.RequestHandlers, HandleRequest()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), VisitGravelLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), while()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), Argument(), Perpetuum, PerpetuumException(), Check()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, _onCommit(), Rollback(), InDoubt(), Prepare(), Perpetuum.Data, Commit()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), MarketGetInfo, foreach(), catch(), Perpetuum.RequestHandlers.Markets

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), CheckResult(), GetRandomPos()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): Wallet.cs, GetBalance(), Perpetuum.Wallets, Wallet(), OnCommited(), ToString()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), GetTagger(), Perpetuum.Units, ITaggable

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), TryGetValidPosition(), ValidateMessage(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, if(), foreach(), catch(), TryAdd(), OnPropertyChanged()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), Perpetuum.Services.ItemShop, ToDictionary(), RemoveFromContainer(), CheckGlobalLimit()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, UnlockedSpark(), ToDictionary(), if()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), SparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, IArtifactRepository, DeleteArtifact()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), GoodiePackRedeem(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), if(), foreach(), ProcessManager(), StopProcess()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionHistory(), GetExtensionHistory()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAdminTake(), HandleRequest()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy, HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnCPRG, using()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, OnStartup(), if(), Shutdown()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, if(), GetIntrusionSiteInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest(), RemoveMissionStructure

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneHealAllWalls

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), FriendInfo(), ToDictionary(), Perpetuum.Services.Social

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), CorporationTransfer, using(), Perpetuum.RequestHandlers.Corporations

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), AdminCommandRouter(), if(), ParseAdminCommand(), TryInvokeCommand()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneUploadScanResult()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder, FindSpawnPosition(), FindNextRoamingPosition()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), HandleRequest(), for(), Perpetuum.RequestHandlers

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear, using(), HandleRequest()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, HandleRequest(), if(), Perpetuum.RequestHandlers.TechTree

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentCancel, HandleRequest(), using()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), SendSafeSpawnPoints()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI(), Enter(), ToEscortIndustrialDroneAI()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), CreateBeam(), Perpetuum.Modules.Terraforming, OnAction(), ConsumeAmmo()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, ToString(), DirectPresenceConfiguration(), PresenceConfiguration()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, RebuildSlots(), if(), PopulatePicks(), LoadFromGenxy(), foreach()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, PollGet, HandleRequest()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionRandomPoints(), HandleRequest()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), RobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), Perpetuum.Zones.RemoteControl, AddProperty(), RemoteControlledUnit

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), AddProperty(), GangModule()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), for(), OnUpdated(), OnUpdating(), OnAreaUpdated()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, MaterialHelper(), GetMaterialInfo(), LoadMaterials()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus, using()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), SelectActiveRobot()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset, using()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), HandleRequest(), CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, ToHomeAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter(), FillModuleActivators()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), if(), CharacterIsOnline(), Perpetuum.RequestHandlers.Characters

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), Perpetuum.RequestHandlers, GetNews, HandleRequest()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), ChannelCreate(), using(), Perpetuum.RequestHandlers.Channels

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), HandleRequest(), ExtensionReset, Perpetuum.RequestHandlers.Extensions

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadCloneExtendedAsync(), LoadAsync(), IN(), for(), Perpetuum.AdminTool.NewItem

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Log(), DelegateLogger(), _logger(), Perpetuum.Log.Loggers

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if(), TileScannerAmmo()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate(), AcceptVisitor()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, AffectOutpostStability(), HandleMessage(), if(), Perpetuum.Services.EventServices.EventProcessors

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), Perpetuum.Zones.Terrains.Materials, MaterialInfo, ItemInfo()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneKillNPlants, HandleRequest()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, if(), GetLootItemBuilder(), RelicLootGenerator(), RelicLootItems(), RelicLoot()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterTransferCredit

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, return(), ToEnumerable(), while()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), Perpetuum.Zones.Intrusion, ToString(), StabilityBonusThreshold()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), Perpetuum.Services, DoRefresh()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), IContainerAccessChecker, Perpetuum.Containers, CheckDockedState(), Create()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), Enter()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, CharacterTransactionLogger, BuildCommand(), if()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper(), GetStrongholdTargets()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetAltitude(), GetValue()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), FromLength(), return(), Perpetuum, GetHashCode()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), CanUse(), if(), PerpetuumException(), switch()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), for(), if(), GenxyWriter(), WriteChar()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, CreateDeployableItem(), PerpetuumException(), if(), CanDeploy()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), Packet(), Perpetuum.Players, ErrorPacketBuilder()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), SetRobotTint, Perpetuum.RequestHandlers, HandleRequest()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, Perpetuum.RequestHandlers.Zone.PBS, GenerateTerritoryDictionary(), foreach(), HandleRequest(), PBSGetTerritories

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), OnPresenceExpired(), OnFlockRemoved(), InterzonePresence(), if()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), Node(), Perpetuum.Zones.NpcSystem.AI, CompareTo()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), Perpetuum.Items, Open(), LootInfo()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), foreach(), Perpetuum.Units, Build()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), GetCenter(), Ground(), GetRandomPosition(), Perpetuum

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), ProximityProbeSetName(), using(), Perpetuum.RequestHandlers

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), CanApplyEffect(), Perpetuum.Modules.EffectModules, OnStateChanged(), AcceptVisitor()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), DetectionModule(), AddProperty()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, using(), HandleRequest()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), IsValidPosition(), for(), Perpetuum.Zones.Terrains

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), foreach(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), return()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), Perpetuum.Zones.Effects, EffectPacketBuilder(), if()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), VolunteerCEOProcessor(), foreach(), Perpetuum.Groups.Corporations

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), if(), Perpetuum.Services.Relay, ServerInfoService()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, ITerrain, GetLayerByType()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), RandomFlockReader, Init(), Perpetuum.Zones.NpcSystem.Presences

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyAreaToByteArray(), CopyFromStreamToArea(), IUpdateableLayer, Perpetuum.Zones.Terrains

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), foreach()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, AddEffectModifier(), CalculateValue(), Perpetuum.Modules.ModuleProperties, IsRelated(), foreach()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), PBSBreakConnection, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect, HandleRequest(), using()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, fixed(), Perpetuum.Network, catch(), SetKeepAlive()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, foreach(), for(), Perpetuum.Collections.Spatial, while(), Query()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), Create(), switch()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, Perpetuum.Collections.Spatial, Size(), CalculateGridSize()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, HandleRequest(), Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, CalibrationProgramCapsule(), Activate(), CalibrationCapsuleRecord()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), GetByDefinition(), DefaultPropertyModifierReader, Perpetuum.Items

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), if(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor, VisitLiquidLayer(), VisitGravelLayer()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, ZoneClearWalls, if(), HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, GetBySteamId(), Insert(), FakeAccountRepository(), Update(), Perpetuum.Tests.Fakes.Sessions

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Clear(), Log(), Perpetuum.Tests.Fakes, lock()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), if(), foreach(), return(), PBSEnergyWell()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, RedeemableItemActivate(), HandleRequest(), using()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), Init(), EPBonusEventService(), using(), Dispose()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), Build(), WreckBeamBuilder(), Perpetuum.Units

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), switch(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), GetCredit(), ICharacterCreditService

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), GetNames(), if(), ToEnumerable(), return()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Start(), NullMovement, Update()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DrillerModule(), DoExtractMinerals(), CheckEnablerEffect(), foreach()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates, if()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, Ping, HandleRequest(), if()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, Account, ForceConfirmEmail(), ToDictionary()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, ZoneSOS()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), if(), Perpetuum.Tests.Infrastructure, lock()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, LoggerCache(), Load(), ChannelLogger(), LoggersModule, Perpetuum.Bootstrapper.Modules

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), if(), SetComponents(), foreach(), RandomCalibrationProgram()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, using(), OnPBSStopFacility(), catch(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Update(), ToActiveAI(), TurretAI(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainerOrThrow(), foreach(), Perpetuum.Zones, FindContainer(), ZoneExtensions

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), BaseGetInfo(), if()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), ContainerLogger(), WriteLog(), AddLogEntry(), if()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, UpdateControlInfoWithinRange(), for(), if(), ProcessCircleHardEdge(), using()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, Convert(), DelegateConverter(), _converter()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, SignOut, using(), HandleRequest()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), RequestStarterRobot

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, foreach(), if(), RobotSetup()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, if(), MissionArtifactGenerator(), GenerateArtifacts()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Get(), Perpetuum.Services.ExtensionService

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), Perpetuum, foreach(), DateTimeOffset(), Clear()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationHangarSetName

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), DestructionSAP(), if(), OnDead(), GetWinnerCorporationEid()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), ZoneNpcFlockSetParameter, if(), Perpetuum.RequestHandlers.Zone

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), Perpetuum.AdminTool.Loot, NpcLootRepository(), LoadAllAsync()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), if(), PBSConnection(), AddWeight(), GetHashCode()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, FlockSummary, LoadAllAsync(), FlockLoad

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), BuildConnectionString(), Perpetuum.AdminTool.Settings, ConnectionSettings

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), TrainingReward(), Perpetuum.Zones.Training.Reward, GetAllRewards()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Health_ClampedToByteRange(), PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), Perpetuum.Tests.Unit, PlantRuleTests

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), if(), PrintDebug(), foreach(), GetLootItems()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), ArtifactLoot(), IArtifactLoot, Perpetuum.Zones.Artifacts

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), GetRifts, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, Container, GetContainersWithItems(), return(), GetOrThrow()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), Perpetuum.Collections, LazyLookup(), Contains()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, Perpetuum.Common.Loggers.Transaction, Builder(), TransactionLogEventBuilder()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Info_is_recorded(), Perpetuum.Tests.Unit, Exception_is_recorded_as_an_exception_event(), RecordingLoggerTests()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), ProductionCancel(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), GetMarketState(), MarketStateRequestHandler()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCleanUp(), foreach()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetAvatar

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailOpen

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailOpen, using()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Init(), Perpetuum.Services.ProductionEngine, ProductionComponent(), ProductionDecalibration(), ItemResearchLevelFilter()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, RealMaxSlotsPerCharacter(), Reprocessor(), ReprocessQuery(), if(), CollectReprocessSession()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, SpawnRift(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), PveRiftSpawnPositionFinder(), RiftManager()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, GenerateDeliveryHelpers(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverSingleMission(), DeliverMissionByRequest()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Update(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), if(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), using()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), TransferData()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), Perpetuum.RequestHandlers.Production, ProductionRepair(), HandleRequest()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ScanItems(), Perpetuum.Zones.Scanning.Modules, HandleOffensivePVPCheck(), ItemScannerModule(), BuildScanResultPacket()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Scanner()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneSampleEnvironment, HandleRequest()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), AddProperty(), OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, while(), using(), new(), AutoMarketRepository(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, OnOrderTypeFilterChanged(), foreach(), if(), ApplyFilter(), CanRefresh()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), Translate(), CanRefresh(), AutoMarketStatisticsViewModel()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnSave(), OnConnectionCreated()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), ActiveEnergyState(), PBSFacilityUpgradeNode(), WarmUpenergyState(), EnergyStateFactory()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), ItemPriceHelper(), Visit(), foreach(), if()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), var(), while()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): Channel.cs, GetMember(), Channel(), SendToOne(), SendToAll(), if()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionFreeLockedEp()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToString(), ToDictionary(), randomQuantity(), Perpetuum.Items, GetHashCode()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, InitStateMachine()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, IsPassed(), GlobalTimer(), if()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), AlarmSwitch(), RegisteredPlayer(), OnPeriodOver(), if()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), GetOrAddCorporation(), Factory(), switch(), Perpetuum.Groups.Corporations

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, ProductionLineDelete(), HandleRequest(), using()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Perpetuum.Bootstrapper.Modules, RelicsModule, Load()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), GetDynamicTemplateDefinition(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CheckTargetForForgeAndThrowIfFailed()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), CorporationBulletinModerate(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, ExtensionTest(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, Log(), foreach(), CompositeLogger()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, if(), GangInfo(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), ITechTreeInfoService, Perpetuum.Services.TechTree, GetNodes()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), if(), StandingList()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), HandleRequest(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate(), using()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RequestInfiniteBox

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using(), PBSFeedItemsHander

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), Perpetuum.Zones.Beams, if(), GetBeamByDefinition()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, using(), Dock, HandleRequest()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeRetractOffer()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), GetAggregateFields(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), With(), Build(), SetID(), WithDefinition()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, HandleRequest(), StackSelection, using()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, HandleRequest(), Perpetuum.RequestHandlers, foreach(), catch()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckCombatState(), CheckContainerType()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), MineralScanResultUploadFromItem, Perpetuum.RequestHandlers, HandleRequest()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, FiniteStateMachine, ChangeState(), Update(), Perpetuum.StateMachines

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Update(), ToHunterRetreatAI(), Enter(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationMyStandings()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Insert(), Perpetuum.Robots.Fitting, if(), Update(), Delete()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), OnError(), Dispose(), Perpetuum.Reactive, Observer

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), MailDelete, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Create(), return(), DefaultSystemContainer, Perpetuum.Containers.SystemContainers

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), MailMoveToFolder, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCreate(), foreach()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), ApplyMiningAmountModifier(), Perpetuum.Modules, TryGetMiningAmmoModifier(), CalculateValue()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, UseItem(), if(), Perpetuum.Zones.Training

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), CanDeploy(), if(), Perpetuum.Deployers

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), Perpetuum.RequestHandlers, EpForActivityDailyLog, foreach()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterNickHistory, foreach(), HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, GetStanding(), GetStandingForDefaultAlliances()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), _formater(), DelegateLogEventFormatter()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using(), ExtensionFreeAllLockedEpByCommand()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, while(), IsPassable(), Build(), Generate()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), GetThis(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), if()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), GiftOpen()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), if(), Modify(), ItemPropertyModifier(), Create()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, Init(), CachedRobotTemplateReader()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Unpack(), Perpetuum.Items, Visit()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), foreach(), if(), PresenceManager(), AddPresence()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), OnUpdate(), Perpetuum.Zones.PBS, PBSActiveObject(), PBSActiveObjectAction()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), Perpetuum.Zones.PBS, PBSObjectSaver(), if()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository(), LoadAllAsync(), while()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, ProductionResearch(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), switch(), ZoneClearLayer

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), PseudoThreat(), RefreshThreat()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, FindClosestWalkable(), CheckResult(), Find(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), Perpetuum.Host.Requests, RequestHandlerProfiler(), IRequestHandler

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), if(), NotImplementedException(), PerpetuumException(), CreateFromRecord()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), Perpetuum.Services.ExtensionService, ExtensionInfo(), ToString()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, NullLootGenerator, Perpetuum.Services.Looting, GetInfos(), Generate()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), Perpetuum.Services.Mail, ToSimpleDictionary(), MassMail

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRetrieve

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), GetStaticZoneEffects(), catch(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess(), if(), return(), foreach()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInProgressHandler()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment, using(), HandleRequest()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneDecorLock, HandleRequest()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), HandleRequest(), Perpetuum.RequestHandlers, GetZoneConfigDictionary()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, GetBlockingHeight(), return(), CheckConsistency(), ToString(), PlantRule()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, Perpetuum.RequestHandlers.Channels, ChannelLeave(), HandleRequest(), if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, ItemCountOnZone()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, AddInvite(), if(), GangInviteService(), Update(), Start()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, MarketAveragePriceEntry(), if(), LoadAveragePrice()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, Init(), RecalculatePricesAndRenewOrders(), if(), using(), catch()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetAllRaceExtensions(), ExtensionReader(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest(), TransportAssignmentDeliver

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, if()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, OnMineralScanned(), if(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, HandleRequest()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), using(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest(), using()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Build(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxLockedTargetsProperty()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), GetPlayer(), ZoneManager, IZoneManager, Perpetuum.Zones

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, HandleRequest(), if(), Perpetuum.RequestHandlers.Mails

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), InitializeComponent(), OnCloseClick(), Perpetuum.AdminTool.Views

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, SendStateToClient(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, IRelayStateService

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentSubmit, using()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting, GetAll(), Get()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), Perpetuum.Services.Weather, _onNext()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, JumpAnywhere(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), TryGetWeatherMessage(), GetEffect()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Build(), ToDictionary(), Validate(), Create()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Perpetuum.Zones.Beams, Clear(), IBeamService

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDeleteApplication

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationDocumentDelete, HandleRequest()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), if(), FieldEccmEffectGenerator(), GetTargetsByPosition()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), return(), SetDecor(), catch(), if()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Load(), CachedRobotTemplateReader(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, if(), InitMedicine(), return(), DecreaseMedicineAmount(), WallHealerDeployer()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), foreach(), CharacterList(), Perpetuum.RequestHandlers.Characters

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, LimitedBoxContainer, if(), AcceptVisitor()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), BaseSelect

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), Perpetuum, IsNullOrEmpty(), if()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, HandleRequest(), if(), CharacterSearch, Perpetuum.RequestHandlers.Characters

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetList

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), ToString(), Artifact(), Perpetuum.Zones.Artifacts

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), CreateFromDictionary(), Perpetuum.Items.Templates, OnBuild(), ToDictionary()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, LoadExtensionCategories(), ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSettingsGet

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, Perpetuum.Units.DockingBases, SelectSpawnPosition(), Visit()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailSend, HandleRequest()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSAPSubmitItem

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, AddReader(), CompositeArtifactReader()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, Perpetuum.RequestHandlers, AddNews, HandleRequest(), using()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), OnCharacterLogin(), Perpetuum.Services.Seasons, ISeasonService

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToDictionary(), Perpetuum.Groups.Corporations, ToString()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, ToString(), GetHashCode(), if(), int()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, if(), Perpetuum.Services.Mail, toDictionary()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), if(), Perpetuum.Items.Helpers, PerpetuumException(), LoadItemOrThrow()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions(), GetOptionsByRequest(), GenerateConfigMissionOptions()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, Create(), AdminCommandData, CommandArgs()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Update(), WasExtensionPointsCheckToday()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), Perpetuum.Zones.Blobs, IBlobHandler, ApplyBlobPenalty()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), catch(), Dispose(), if(), PlayerMoveChecker()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, HandleRequest(), MissionResolveTest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteStart

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, if()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit(), HandleRequest(), if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerAreaUpdated(), INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerUpdated()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSFeedableInfo, if()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Perpetuum.Zones.NpcSystem, OnSummonSuccess(), Initialize()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, using(), MarketTaxChange, HandleRequest()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationRename()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), using(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, catch(), LogExceptions(), if()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), UpdateNews

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), ChangeModule(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, ToInactiveAI(), InactiveAI(), Enter()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), ProductionRefine(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), ProductionReprocess(), using(), Perpetuum.RequestHandlers.Production

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert(), ConvertBack()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), RobotEmpty, Perpetuum.RequestHandlers, HandleRequest()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), IndustrialTurret(), Kill(), EjectCargo(), IsHostile()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Standings, ForceStanding()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, if(), Stop(), catch(), Start()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, if(), lock(), catch(), while(), PathFindService()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), OnRequipUnit(), if(), ProcessDamage()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), Destination(), CustomRiftConfigReader(), CustomRiftConfig(), GetById()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), MissionAdminListAll(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, HandleRequest(), ZoneFillGroundTypeRandom, IsGroundTypeFilled(), Perpetuum.RequestHandlers.Zone, PickRandom()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, SetCredit(), GetCredit(), Perpetuum.Accounting.Characters

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, if(), CharacterSetNote

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), GetNodes(), CachedTechTreeInfoService()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), MineralScanResultCreateItem

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), Perpetuum.Builders, builder(), AnonymousBuilder()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationDocumentTransfer

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, foreach(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), AddSetMemberViewModel()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), GetTargetsByPosition(), if()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), Perpetuum.RequestHandlers.Zone, UseItemVisitor(), if()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), EntityFactory(), Perpetuum.EntityFramework, if()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), GetCharacterSocial(), SocialService, Perpetuum.Services.Social

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), HandleRequest(), CorporationSetColor, Perpetuum.RequestHandlers.Corporations

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ArtifactScannerAmmo(), if(), AcceptVisitor()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), for(), UpdateSlopeByArea(), SlopeLayer(), CheckSlope()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneSelfDestruct()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), for(), MineralExtractor(), MineralDistance()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, HighScore(), Perpetuum.Services.HighScores, ToDictionary()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), HighScore(), if(), CreateHighScoreFromRecord()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), for(), if(), CollectEnvironmentFromPosition()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsSet

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnAction(), if(), OnRepair()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), switch(), SocialFriendRequest

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), if(), LookUpContainerForMissionDeliverItems(), foreach()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), if(), NotifyClient(), foreach()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), MailList, Perpetuum.RequestHandlers.Mails

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, Perpetuum.Host.Requests, IRequest

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), ICorePumpHandler, AddToDictionary(), Perpetuum.Zones.PBS

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeList()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), foreach(), if(), GiveExtensionPointsToAccounts()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, ToHomeAI(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), GetResearchLevels()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, SystemInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), OnApplyingEffect(), if(), SetupEffect()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), if(), foreach(), DrawEntriesOnBitmap()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), EconomyRepository(), using(), if()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), Perpetuum, return()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots(), DrawResultOnBitmap()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoSelectNpcsFromPool(), DoStrictDefinitionFlocks(), CreateAndAddFlock()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), Perpetuum.Units, IUnitVisibility

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, PBSGetLog, HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Perpetuum.Zones.Scanning.Results, Build(), foreach()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), DeleteMineralNode()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), StripPartRefKeys(), Build(), Perpetuum.AdminTool.NewRobot

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Perpetuum.Network, Post()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, Compute(), IEquipmentSetBonusCalculator

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), GetWithItems(), if(), ContainerHelper()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, GetTargets(), Perpetuum.Zones.Effects

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), foreach(), if(), MiningLogHandler()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), LoadEnvironmentSql(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), Perpetuum.Zones.Movements, Start(), foreach()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), return(), BuildConstructionAmmoLoot(), GetByLevel()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, EnqueuePathFinding(), IPathFindService, Perpetuum.Services.PathFind

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, RechargeCore(), Perpetuum.Units

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), Perpetuum.Services.ProductionEngine, if(), Factory()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, IntrusionsModule

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), GetHashCode(), Perpetuum, return()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply, HandleRequest()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), IConvertible, Perpetuum.Converters

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), Perpetuum.Tests.Regression, The_recalculation_runs_inside_a_transaction()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), Perpetuum.Accounting, AccountTransactionLogEvent()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, IEntityVisitor, Visit()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), if(), foreach(), NotOfTypeHolder()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, if(), Update(), Perpetuum.Timers, Reset()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Get(), Contains(), Add()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, ILogEventFormatter, Format()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), BufferedLogger(), Log(), Perpetuum.Log.Loggers

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), CalculateValue(), OnPropertyChanging()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, ArmorMaxProperty(), OnAfterPropertyChanging()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Update(), Stop(), Factory()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), Perpetuum.Groups.Gangs, if()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, ChannelBan(), HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), DefaultLogEventFormatter, switch(), Perpetuum.Log.Formatters

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, HandleRequest(), if(), foreach(), Perpetuum.RequestHandlers

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture(), Dispose()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), CreateDeployableItem(), Perpetuum.Zones.PBS

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems(), PBSMiningTower

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), PBSEgg(), DoSummon(), if()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), WriteLog(), ToInactiveAI(), Exit()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), GetEpForNpc(), Perpetuum.Zones.NpcSystem

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), OnUnitTileChanged(), SelectOptimalLockIndustrialTargetFor(), if()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), IRandomFlockReader

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, catch(), foreach(), if(), SetStatus()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), PseudoThreatManager(), CleanExpiredThreats(), lock()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, CorporationHangarListOnBase, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, UnitUpdatePacketBuilder(), Build()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEnvironmentDescriptionList

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), AmmoProperty(), Perpetuum.Items.Ammos

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart(), HandleRequest()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), using()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), if(), SendWelcomeMail(), SendMail()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Perpetuum.Zones.Beams, Build()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, Init(), GetModifiers(), if()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), CreateMessageToClient()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules.RemoteControl, if(), CreateAndConfigureRcu()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), TestOne(), Perpetuum.Services.MissionEngine, for()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), GetEnums, Perpetuum.RequestHandlers

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, if(), catch(), HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, ServerShutDownState(), HandleRequest()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), Perpetuum.Services.ProductionEngine, ProductionDecalibration()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), IProductionDataAccess, Perpetuum.Services.ProductionEngine

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, HandleRequest(), Perpetuum.RequestHandlers, GetDistances

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), for(), if(), DrawRamp()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), foreach(), GetSuppliedItem(), ItemSupply()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, NewsCategory(), HandleRequest()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, foreach(), using()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), foreach(), if(), EndMassProduction()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, foreach()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ToDictionary(), Perpetuum.Services.Trading, GetTradeInfo(), ItemTradeInfoBuilder

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Extension(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, if(), Perpetuum.Services.Sessions, ClearForAccount()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, DeselectCharacter(), HasFreeSlot()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Perpetuum.Log.Loggers, Log()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionForceEnd()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultCorporations()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach(), switch()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, GetUnitInfo(), CombatLogHelper()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner, Scan()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, Perpetuum.Zones.Effects, OnRemoved()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), AccountCreditHandler(), if(), ProcessCreditPayments()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Enter(), Exit(), Update()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), LoadAccount(), Perpetuum.RequestHandlers

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerMessage

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, SetMaxUserCount(), HandleRequest()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), ITrainingRewardRepository

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), Perpetuum.Zones, foreach()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), GetSpawnPosition(), IsPresenceInSpawningState()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, if(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, GetCurrentDayTime(), IGameTimeService, Perpetuum.Services.Daytime

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Contains(), Diagonal(), ToArea(), Position()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole(), HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), ChannelSetPassword(), Perpetuum.RequestHandlers.Channels

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, MarketListFacilities(), HandleRequest()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, GoodiePackList(), HandleRequest()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetHighScores()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest_old()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ProductionItemInfo(), ToDictionary()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), foreach(), GetResearchLevel(), if()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), foreach(), ProductionDataAccess(), if()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, RelayClose(), HandleRequest()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAll()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), Get(), CreateRobotFittingPresetFromRecord(), DeleteById()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnDispose(), OnCompleted(), OnNext()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest(), LoadAccount()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), ConvertTo(), GetAllByCorporation(), ToDictionary()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, ToDictionary(), EffectInfo(), Perpetuum.Zones.Effects

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteList, HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), Perpetuum, if()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionSpots()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository, GetZoneEffects()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), DefaultItemPropertyModifiers(), Perpetuum.Items

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), if(), GetExpiredVolunteers(), VolunteerCEOService()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), if(), GetAll(), VolunteerCEORepository()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitReader, GetAll()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), IRobotTemplateRepository, Perpetuum.Items.Templates

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), OnBuild(), ItemTemplate(), if()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), HandleRequest(), CreateNewCharacter(), Perpetuum.RequestHandlers.Characters

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory(), HandleRequest()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), foreach(), if()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, Perpetuum.Host.Requests, ZoneRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, Perpetuum.Collections, Add(), GetRandom()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime, HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), foreach(), TransferCredit(), Trade()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, SparkTeleport, ToDictionary()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), UpdatePoints(), Perpetuum.Services.TechTree, GetAvailablePoints()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), HarvestLogHandler(), foreach(), WriteHarvestLogToSql()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentList

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), ToString(), Perpetuum.Collections.Spatial

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, CompareTo(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetDefaults()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, HandleRequest(), DecorCategoryList

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), Perpetuum.AdminTool.Views, AutoMarketTradeListView()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity, EntityAttributeFlags()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), Perpetuum.RequestHandlers, FreshNewsCount

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), ExtensionLearntList, Perpetuum.RequestHandlers.Extensions

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), CompareTo(), AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), foreach(), Perpetuum.Zones

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, Clear(), if(), OnPropertyChanging()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), Visit(), if(), ContainerAccessChecker()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), ICharacterProfileRepository, Perpetuum.Accounting.Characters

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), Perpetuum.Accounting.Characters, CharacterProfile

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, SetupEffect(), CreateAndConfigureRcu(), Perpetuum.Modules, if()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, ToDictionary(), Perpetuum.Zones.PunchBags

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketSetState()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), CalculateValue(), Perpetuum.Items

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAccessLevel(), Get(), GetAll(), Delete()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnAction(), if(), OnTargetScanned()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), AttackCombatDroneAI(), if(), ReturnToHomePosition()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty(), CalculateValue()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, return(), catch()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), Perpetuum.Zones.PBS, NodeAttackedEventArgs()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MtProductsModule

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), ConsumeAmmo(), Perpetuum.Zones.PBS, OnAction()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, Terrain, GetLayerByType()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, OnUpdating(), for(), if()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor(), AddProperty()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), if(), Perpetuum.Data

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), if(), MiningAmmo(), MiningCycleTimeModifierProperty()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), IsEnoughCapacity(), ToDictionary(), if()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), NormalRoamingPathFinder(), return(), Node()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), Perpetuum.Data, catch()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Add(), GetEnumerator(), Remove()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), OnRemoved(), if(), Effect()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, IMessage, ToBytes(), Perpetuum

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, PathFindInfo(), HomePathFindInfo()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), SendOnlineStateToFriends(), Perpetuum.Services.Social

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), return(), ToInsertString(), Perpetuum

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, ToDictionary(), Perpetuum.Services.TechTree

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ParentOf(), Perpetuum.AdminTool.Entities, ContainsOrEquals(), CategoryFlagsNode

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, HandleRequest(), Quit, Perpetuum.RequestHandlers

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach(), GetNonPersistentArtifactIds()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), ArtifactLootItems(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), CombatDrone(), IsCommandBotPrimaryLock(), IsHostile()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), LoadPackageItemsAsync(), LoadAllPackagesAsync(), Perpetuum.AdminTool.Packages

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), Perpetuum.Items.Templates, foreach(), if()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), BuildRoots(), while(), Perpetuum.AdminTool.Entities

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), OnBuild(), Create(), Perpetuum.Items.Templates

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), ISessionManager, Perpetuum.Services.Sessions, Get()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRetreatProperty()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, CombineHashCodes(), return()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, Perpetuum.RequestHandlers, ServerShutDown(), HandleRequest()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), if(), SetWithAbsoluteExpiration(), Set()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, for(), OnProcessReceivedRawData(), OnProcessOutputPacketData()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetBuildings

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), MissileWeaponModule(), AddProperty(), if()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMoveUnit()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Perpetuum.Network, ConnectionActivity(), IsSilentForLongerThan(), Touch()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), GetSetIdsForDefinition()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), GetZone(), if(), ContainsZone()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), using(), while(), NewItemRepository()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSetInsurance

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), BuildPacket(), Perpetuum.Zones.Locking, VisitUnitLock()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder(), Build()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), OnPropertyChanged(), OnIsLoadingChanged(), TotalOut()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), RefreshAsync(), CanRefresh()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), OnPropertyChanged(), catch(), TryAdd()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, foreach(), OnIsLoadingChanged(), catch(), if()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), Behavior(), NeutralBehavior(), PassiveBehavior()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), Perpetuum.Reactive, AnonymousObservable()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Build(), Robot, GetOrThrow()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, if(), CreateDebugBeam(), CreateBeam(), CreateBeams()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), OnNext(), Perpetuum.Services.Daytime

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetState()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Perpetuum.Host, Stop(), Update(), if()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, Perpetuum.AdminTool.Common, CreateInstanceCore()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onCompleted(), _onRollback()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionData()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultList

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), NotImplementedException(), GetNextPresence(), NpcReinforcements()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), if(), TryGetPlayer()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), StartRetreatPath(), foreach(), if()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), LockHostile(), IsHostile()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetCorporation(), SetContainer(), SetInvolvedCorporation()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, getWeatherState(), CreateUpdatePacket(), Update(), Perpetuum.Services.Weather

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, UseItem(), IUsableItem

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SendProgressToPlayer(), if(), SpecimenProcessingSAP()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Perpetuum.Services.EventServices, Upsert()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), ItemDeployerHelper(), Perpetuum.Deployers

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, catch(), GetDictionary()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase, HandleRequest()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath, HandleRequest()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountGetTransactionHistory()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), catch(), Node(), if()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), StandingHistory()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), ConfigOnlyAllowAdmins(), if(), Perpetuum.Services.Relay

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), Perpetuum.Services.Relay, ILoginQueueService

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, ToSql(), Perpetuum.AdminTool.Editing

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), if(), Perpetuum.Zones.Artifacts.Scanners

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), if(), PersistentArtifactGenerator()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, if(), Perpetuum.RequestHandlers, catch()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), if(), CellCoord()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), TerraformableAltitude(), BarrierInfo()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, AppendPartStats(), foreach(), if()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), foreach(), if()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, while(), Update()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), if(), Equals()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), TimedProcess(), ProcessDecorator()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), ToHumanTimeString(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, IPathFindInfo, Perpetuum.Services.PathFind

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), ProductionDescription(), foreach()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), SparkRepository(), GetAll()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), PerpetuumException(), CharacterCreate()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), if(), ReprocessSessionMember()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), SendStateToAll(), RelayStateService()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, Build(), foreach()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), if(), CorporationHandler()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, QueueSave(), if(), OnPropertyChanged()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), ApplyEffectToTargets(), if()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), SteamListAccounts(), CreateNewSteamAccount()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), GenxyString(), Equals()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, foreach(), Build()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), PerpetuumException(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), Clear(), if()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), Perpetuum, fixed()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), using(), CreateMessageToClient()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), Visit(), ContainerFinder()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFixPBS

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), RepathToTarget(), if()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), if(), PickCalibrationAttribute_Click()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), ToAttackCombatDroneAI(), GuardCombatDroneAI()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), if(), WriteLog()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, ToAggressorAI(), if(), HomingAI()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline, HandleRequest()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), if(), ExtensionRemoveLevel()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), OnIsLoadingChanged(), catch()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, new(), EXISTS(), COUNT()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), WriteLog(), if()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), if(), AddEffectModifier()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), if(), foreach()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), RefreshAvailableMaterials(), OnPropertyChanged()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), foreach(), RebuildAmmoPicks()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, if(), UpdateStatus(), catch()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), foreach(), RefreshDerivedAsync()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), Perpetuum.Tests.Integration.Infrastructure, catch()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), CreateAccountFromRecord(), Get()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), Perpetuum.Robots, foreach()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), if(), LoadFromDb()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned(), IsInRange()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), WeatherInfo(), if()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), TechTreeNode(), if()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence(), InitStateMachine()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, foreach(), CustomDictionary(), if()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, if(), PassableMapBuilder(), foreach()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), OnCompleted(), action()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), InDoubt(), if()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), OnPropertyChanged(), ToString()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), TechTreeUnlock(), PerpetuumException()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), Flush(), if()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), if(), GetGangMembers()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), Equals(), if()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), OnEffectRemoved(), if()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), IntervalLayerSaver(), SaveLayer()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), catch(), OnPropertyChanged()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitLayer(), VisitOreLayer(), VisitMineralLayer()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), OnPickAttributeClick(), if()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), if(), SetAmmo()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), ConvertFromString(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), Deploy(), LogTransaction()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator, RandomWalkMineralNodeGenerator()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, Generate(), MissionStructureNameGenerator

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), Hostile(), OnThreatUpdated()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), foreach(), if()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), DoConstruct(), ConstructionModule()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.LandMines, CanDeploy()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), RandomWalkableAroundPositionFinder(), if()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), Perpetuum.Services.ExtensionService, if()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), if(), NpcStateAnnouncer()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), OnStateChange(), if()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), Add(), QuadTree()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), _chatLoggerFactory(), GetChatLogger()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), if(), SensorJammerEventArgs()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), ForceGrowWall(), if()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, IsHostile(), SentryTurret(), if()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, Equals(), RemoteChannelEventHandler()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), HybridRobotBuilder(), if()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, NPCCheckCondition

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), foreach(), if()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Fix(), Perpetuum.EntityFramework

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), if(), PerpetuumException()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), IsInLineOfSight(), OnDebugLOS()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), OnValidate(), Create()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), if(), PickAttributeInventory_Click()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), SilentFor(), if()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), OnIndustrialValueUpdated(), IndustrialTarget()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), GetAffectedTargetsRecursively(), ScorcherModule()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateField.cs, AggregateField.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, Perpetuum.Services.Mail, MailFolder.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, if(), return()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, SentryTurretRetreatAI(), if()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, ZoneExitType.cs, Perpetuum.Zones

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneType.cs, ZoneType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2605 - "File (Community 2605)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, AddProperty(), IndustrialRemoteControllerModule()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

