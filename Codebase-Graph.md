# Graph Report - src  (2026-09-22)

## Summary
- 20932 nodes · 35340 edges · 2762 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `UnpackItems` - 3 edges
3. `RemoveModule` - 3 edges
4. `SetItemName` - 3 edges
5. `SeasonRepository` - 3 edges
6. `TrashItems` - 3 edges
7. `UnstackAmount` - 3 edges
8. `ListContainer` - 3 edges
9. `LootItemRepository` - 3 edges
10. `RelocateItems` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, RemoveFromChannel(), RelayOpen(), ZoneEnableDegrade(), ZoneDrawStatMap(), EPBonusSet(), CountOfPlayers(), ZoneLockLayers() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, Update(), UnitProperty(), Unit(), ToDictionary(), TakeDamage(), OnUpdated() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteSuccessLogAllTargets(), WriteAllTargetsToSql(), while(), LoadParticipantsFromDb(), IsTargetLinked(), CollectTargetsByType(), CollectRewardByTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, GetIdByEid(), GetHomeBaseOrCurrentBase(), CreateCacheKey(), CorporationWallet(), WriteItemTransactionLog(), UpdateExtensionsCache(), ResetAllExtensions() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, TeleportToPositionAsync(), SetSession(), SetStrongholdDespawn(), return(), RemoveSelfTeleportEnablerEffect(), OnBroadcastPacket(), LoadPlayerAndAddToZone() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, AcceptVisitor(), LookupPrimaryDefinitionOrSetFromPools(), LookUpSecondaryDefinitionOrSelectItem(), LookUpPrimaryDefinitionOrSelectMineralDefinition(), LockUnitRandomTarget(), Log() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, HasRole(), HasAllRoles(), GetMembersWithAnyRoles(), GetMembersFromDb(), GetMaxmemberByCharacter(), OnMemberRoleUpdated() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, SetEnterBeamType(), foreach(), CleanUpLooters(), Create(), LootContainerProgressInfoPacketBuilder() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, OnHandleMissionEvent(), LootZoneTarget(), ItemSupplyZoneTarget(), ItemSupplyEventInfo(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionTargets (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Dispose(), Decode(), Read(), Position(), ParseHexNumber(), ParseEscapedString() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetEpBonusFromSubscription(), GetDeletedCharacters(), GetEpBonusFromEvent(), AddExtensionPointsSpent(), AddExtensionPointsBoostAndLog(), AddExtensionPoints() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleGetModuleInfo(), HandleGetLootList(), OnWeatherUpdated(), OnNext(), OnReceived(), HandleDeployItem(), foreach() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, PopNpcMissionTarget(), MassproduceRandomTarget(), Perpetuum.Services.MissionEngine.MissionTargets, SubmitItemRandomTarget(), SubmitItemMissionTarget(), UseSwitchRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, TryGetInvite(), Start(), Stop(), IsJoinAllowed(), IsInLeavePeriod(), IsInJoinOrLeave() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, TryMovePlayerOutOfRadius(), SendPBSDockingBaseDeleteToProduction(), DegradeTowardsOriginal(), CreatePBSDockingBase(), CollectFacilityNodeLevelFromInComingConnections(), ValidatePBSDockingBasePlacement(), ValidateExpiringPBSDockingBasePlacement() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpSecondaryDefinitionOrSelectItem(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookupPrimaryDefinitionOrSetFromPools(), TryScaleByTypeOrCopyPrimaryQuantity(), SearchForPossibleSpots(), TryGetResearchableItemFromResearchTarget() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnershipPrivateInfo(), GetOwnerRefundMultiplier(), GetOwnershipInfo(), GetIntrusionSiteInfo(), GetIntrusionEffectLog(), GetIntrusionProductionLog(), GetIntrusionCorporationLog() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, Refine(), QueryCPRGForge(), GetRunningProduction(), GetProductionsByFacilityAndCharacterToDictionary(), GetProductionDescription(), while(), using() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PBSRefineryFacility(), PBSPrototyperFacility(), PBSProductionFacilityHelper(), CalculateResultingPoints(), CalculateCPRGForgeTimeSeconds(), GetMaterialExtensionBonus() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Update(), ToNormal(), ToReinforce(), ToVulnerable(), GetReinforceDetails(), GetReinforceCounterMax() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, GetRewardFee(), CreateDeliveryHelper(), ForceComplete(), Factory(), SendTargetStatusToGangAsync(), ReadSuccessInfo(), return() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetCompleteMissionLine(), GetCorporationPostFixByMissionCategory(), GetDataForClient(), GetLocationByEid(), GetLocation(), GetIssuerById(), GetGeoscanDocumentByMineral() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_scan_container() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, CreateSellOrder(), ClearVendorItems(), CreateBuyOrder(), GetItemsCount(), GetAverageHistory(), GetItemByMarketOrder(), FulfillSellOrderInstantly() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, TrashMe(), IsOnGammaZone(), IsDockingAllowed(), IsDeconstructAllowed(), GetOwnerRefundMultiplier(), GetTerritorialDictionary() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, ToVector2(), TotalDistance3D(), ToPointF(), ToString(), Abs(), IsWithinOrEqualRange(), IsTileChange() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, LoadAmmo(), ITimedModuleState, InitState(), ActiveModule, DecreaseCore(), CheckCore() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, WriteFailure(), TrySnapToPeviousMissionStructureTarget(), SubtractFetchItemsFromComponents(), SumRewardsFromTargets(), ComputeParticipantBonusMultiplier(), CollectComponentsForCPRG(), CollectIncompleteTargetsByType() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, Perpetuum.Robots, OnLockError(), OnUpdate(), OnLockStateChanged(), OnEnterZone(), OnDamageTaken(), OnDeleteFromDb() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Start(), SignIn(), SignOut(), HandleRsaPacket(), HandleRequest(), HandleLocalRequest() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Dispose(), Close(), GetFloat(), GetInt16(), GetGuid(), Perpetuum.Tests.Fakes.Data (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, IsAnyNodeOutsideOfNetworkRange(), if(), IPBSConnectionHandler, INotifyConnectionModified, Perpetuum.Zones.PBS.Connections, ReadConnectionsFromSql() (+25 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, if(), for(), foreach(), DeliverTierReward(), OnSessionAdded(), NotifyOnlinePlayersSeasonStarted() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, while(), UpdatePositionByStructureEid(), ToString(), UpdatePosition(), ToDictionary(), ResolveLocation(), PostLoadedAsConfigTarget() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, DrawMissionTargetLog(), DrawLayers(), DrawMissionByLevels(), return(), SendBitmapFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, CreatePlayersMap() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): Mill.cs, OnDeleteFromDb(), OnRemoveFromGame(), Perpetuum.Services.ProductionEngine.Facilities, Mill, GetTimeExtensionBonus(), LineStart(), GetSlotExtensionBonus() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetOrCreateCalibrationProgram(), GetMaterialPoints(), GetMaterialEfficiencyPercentage(), IsDeletable(), IsAtZero(), GetTimePoints(), GetTimeMultiplier() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, InsertTierClaim(), InsertRedeemableItem(), InsertRedeemableItems(), GetPackageItems(), GetLeaderboardRewards(), GetObjectives(), GetCurrentPoints() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, PerpetuumException(), RemoveFromZone(), RandomRiftPortal(), StrongholdEntryRift(), SetTarget(), SetLevel() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetCharacters(), Exists(), DockingBase(), GetMarket(), GetItemShop(), GetMarketOrThrow() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, switch(), ShouldFlee(), SetGroup(), ProcessIndustrialTarget(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnUpdate() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, ReactStabilityChanges(), ProductionStabilityLoss(), PublishMessage(), InsertDockingRightsLog(), InsertIntrusionEffectLog(), InsertIntrusionLog(), DeploySAP() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendUShort(), AppendStream(), AppendUInt64Array(), ReadGuid(), PutInt(), PutLong(), ReadString() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ProductionFacility(), OnLoadFromDb(), Perpetuum.Services.ProductionEngine.Facilities, MyMissionLocationId(), GetTimeExtensionBonus(), GetStandingPoints(), GetStandingOfOwnerToCharacter() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSProductionFacilityNode(), OnUpdate(), OnUpdateToDb(), OnOnlineStatusChanged(), OnEnterZone() (+21 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, UpdatePrice(), UpdateQuantity(), values(), Delete(), cast(), CreateMarketOrderFromRecord() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, OnLockError(), LockHandler(), IsLocked(), IsInLockingRange(), ProcessNewLocks(), OnLockStateChanged() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, DrillMineralMissionTarget(), DockInMissionTarget(), AcceptVisitor(), ScanMineralMissionTarget(), ResearchMissionTarget(), ScanContainerMissionTarget() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignmentsAsync(), CancelWaitingTransportAssignment(), CleanUpExpiredAssignments(), CharacterDeleted(), TransportAssignmentHistory(), TryDeliverPossibleTransportAssignments(), WHERE() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, ProcessAdvamcementForOneTarget(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcGotKilledInAway(), StartAsync(), ProcessTargetAdvancementLocked(), SendRunningMissionListAsync() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TakeOver(), TryCollectCoreConsumption(), SetReinforceOffset(), SendNodeUpdate(), SendNodeDeployed(), SetOnlineStatus() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Transfer(), SendInsuranceList(), SetVoteTopic(), StartVote(), RemoveMember(), PayOut(), Perpetuum.Groups.Corporations (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, LogoutRequest(), OnStopped(), PerpetuumException(), ZoneSession(), WritePacketLog(), WriteLocalChatLog(), Update() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, UpdateVisibility(), UpdatePlayerVisibility(), SendUpdateToAllPossibleMembers(), return(), ProximityDeviceBase(), OnUpdateToDb(), OnUpdate() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetViewerByDocumentId(), GetSingleDocumentFromSql(), GetRegisteredCharactersFromDocument(), RemoveViewer(), UnRegisterCharacterFromDocument(), RegisterCharacterToDocument() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Character.cs, if(), GetPrivateCorporation(), GetWallet(), GetSocial(), CreateErrorMessage(), CharacterFactory(), Character() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, Serialize(), return(), HasValue(), Perpetuum.GenXY, ConvertDecimal(), ConvertColor(), ConvertDateTime() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, Update(), Zone(), Enter(), AddUnit(), OnUnitDead(), OnGangMemberRemoved(), OnSessionStopped() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, select(), return(), PerpetuumException(), Perpetuum.Groups.Corporations, IBulletinHandler, InsertEntry() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), SetTopic(), Talk(), SetPassword(), Perpetuum.Services.Channels, KickOrBan(), OnSessionAdded() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, foreach(), EndProduction(), CreateWithRandomEID(), EndPrototype(), GetFacilityInfo(), GetAdditiveComponentForMaterial() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): Container.cs, ToDictionary(), SetLogging(), TrashItems(), PerpetuumException(), Perpetuum.Containers, RebuildTree(), CheckAccessAndThrowIfFailed() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, ToString(), WriteLog(), TryWithdrawCredit(), GetReservedItems(), GetByCorporation(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetCorporationPaidProductionsByCharacter() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, IncrementScore(), IncrementNpcScore(), IncrementPlayerScore(), GetPlayerScore(), GetCorporationTopScores(), GetPlayerInfo(), RemoveFromZone() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnEndTimeTextChanged(), OnNameChanged(), OnIsRecurringChanged(), OnRecurrenceGapDaysChanged(), RawSqlChange(), OnStartTimeChanged(), OnStartTimeTextChanged() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetTargetPosition_RandomTarget(), SetDefinitionAsPlantMineralFromPool(), SetDefinitionAsNpcFromPool(), SetPrimaryDefinitionFromItemPools(), SetSecondaryDefinitionFromMissionItemsPool(), if(), CopyZoneInfo() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnUpdateToDb(), OnInsertToDb(), OnDynamicPropertiesUpdated(), OnLoadFromDb(), GetFullTree(), AddManyChild(), EnlistTransaction() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, SpawnPortal(), return(), PublishMessage(), SendMessage(), AnnounceServerWide(), AnnouceRespawn() (+17 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SetPrimaryUpdateDelay(), SelectPrimaryTarget(), SetLock(), SetPrimaryDwellTime(), EjectCargo(), Enter() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, GetNextArea(), GetInfoDictionary(), GetNewArea(), FullMapScan(), PopulateZone(), IPlantHandler (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, ModifyConstructionLevel(), GetDebugInfo(), DoExplosion(), if(), OnInsertToDb(), OnConnectionDeleted() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, RunningMissionList(), PerpetuumException(), RemoveMissionInProgress(), ResetMissionInProgressCollector(), FindMissionInProgressByMissionId(), DecreaseBonus(), FindMissionInProgressByMissionGuid() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfNotNull_throws_when_the_value_is_present(), ThrowIfNotNull_invokes_the_exception_action_before_throwing(), ThrowIfZero_int_throws_on_zero(), ThrowIfZero_long_throws_on_zero() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, RemoveTier(), QueueSaveTier(), RemoveObjective(), RemoveLeaderboardReward(), OnObjectiveFilterChanged(), ExportAsync(), OnIsExportingChanged() (+16 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, CleanUpOneSpot(), ArgumentOutOfRangeException(), AccuracyInfo, CheckConditionsAroundPosition(), while(), switch() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Perpetuum.Robots, ToDictionary(), RobotComponent(), Update(), IsValidSlotTo(), IsUsedSlot(), Initialize() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetMyOpenVotes(), DeleteVote(), CreateVoteDescriptionFromRecord(), EvaluateVote(), InsertVote(), GetVotesByGroup() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, GetArtifactTargets(), CurrentTargetsByType(), AnyTargetForEventInfo(), Factory(), HasAnyCachedTarget(), GetTargetsByProgressUpdate(), GetKioskMissionInfo() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, AcceptVisitor(), DoDamageToPosition(), DealDamageToPosition(), CheckAccuracy(), DoAction(), ModuleAction() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, FindNewAttackPositionAsync(), FillModuleActivators(), Enter(), FindNewAttackPosition(), return(), IsValidAttackPosition(), IsLockValidTarget() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, CreateChannel(), Announcement(), KickOrBan(), IChannelManager, GetPublicChannels(), JoinChannel() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SetSpawnDelay(), SpawnState(), SpawnFlocks(), OnEnter(), OnExit() (+15 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, foreach(), CreateUpdatePacket(), AreaUpdateInfo(), Dispose(), OnAreaUpdated(), IntersectsWith() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, for(), DecreaseValue(), Equals(), MineralNode(), if(), HasValue() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, PerpetuumException(), IsProducible(), InitProductionDescriptions(), LoadProductionsInProgress(), RemoveFromRunningProductions(), ProductionProcessor(), RemoveFacilityFromCache() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GetBeamType(), GetLock(), GenerateHeat(), InitAmmo(), OnAction(), InitState(), LOSCheckAndCreateBeam() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, GetHangarStorage(), GetCorporation(), Perpetuum.Groups.Corporations, OnInsertToDb(), ToDictionary(), SetLogging(), SetHangarAccess() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ReturnReservedItems(), ResearchLab, RemoveStorage(), ResearchQuery(), Perpetuum.Services.ProductionEngine.Facilities, GetTimeExtensionBonus(), MoveItemsToStorage() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyHighwayEffect(), AddInCombatWith(), ApplyEffect(), RemoveInvulnerableEffect(), if(), OnCombatEvent(), Reload() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnInsertToDb(), OnUpdateToDb(), OnUpdate(), OnOnlineStatusChanged(), TryCollectCoreConsumption(), return(), PBSEffectNode() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, catch(), select(), TryGetDockingBaseEidForMarketEid(), InsertAveragePrice(), if(), Init() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), Perpetuum.Services.Insurance, RemoveAll(), select(), IsPrivateInsured(), InsuranceInfoRecordToDictionary(), InsuranceList() (+14 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_kill_definition() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, VisitEnergyState(), VisitActiveState(), Update(), return(), Perpetuum.Zones.PBS, WarmUpRawCoreState(), WarmUpCoreUserNodeState() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetCoreTransferred(), GetCycleTimeMs(), GetCoreConsumption(), GetConstructionRadius(), IsPlaceableOutsideOfDockingbaseRange(), GetTransferEfficiency(), GetMiniDebugInfo() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitMissionConstants(), if(), InitArtifactInfos(), InitGeoscanDocuments(), ResetMissionDataCache(), PerpetuumException(), InitMissionResolveInfos() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, foreach(), if(), CollectSetMemberDefsAsync(), ExportAsync(), AddActivityRatesAsync(), AddLeaderboardRewardsAsync() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddMissionInProgress(), if(), GetOrCreateMissionInProgressCollector(), GetOrAddBonusCollector(), HasCharacterRunningMissions(), UpdateExpiredMissions(), UpdateExpiredBonus() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): Item.cs, while(), UnstackAll(), ToDictionary(), UpdateRelatedProperties(), return(), OnPropertyChanged(), Perpetuum.Items (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetAvailablePlantTypes(), ForEachAreaInclusive(), ForEachAll(), GetAvailableMineralTypes(), GetRandomPassablePosition(), GetPlantPositionsInArea(), GetMineralLayerOrThrow() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, PackageRepository(), OnCurrentModeChanged(), MainViewModel(), OpenSettings(), SeasonRepository(), Logout(), InitializeLookupsAsync() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, using(), TakeOver(), Perpetuum.Zones.PBS, _pbsUnit_Dead(), RemoveFromZone(), OnSave(), OnUnitDamageTaken() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, PackageGenerateAll(), Perpetuum.Accounting, UnlockEpAndReset(), LogTransaction(), InsertExtensionRemoveLog(), IAccountManager (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, IsValidAttackPosition(), return(), Enter(), WriteLog(), UpdateHostile() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, FindMissionOwnerByGuid(), FindIndustrialMissionGuidWithConditions(), Exception(), catch(), Perpetuum.Services.MissionEngine, MissionHelper, MissionAdvanceDockInTarget() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), ToDictionary(), TryCollectCoreConsumption(), SendNodeUpdate(), OnUpdateToDb(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): Channel.cs, ToDictionary(), switch(), SetPassword(), SetAdmin(), SetMember(), SetId(), SendMemberOnlineStateToAll() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToString(), ToPrivateDictionary(), UpdateToDb(), TakeCollateral(), return(), SendCommandWithTransportAssignmentsAndContainer(), SendDeliveryMessage() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, SubscribeLockEvents(), SetPrimaryLock(), UnsubscribeLockEvents(), Perpetuum.Robots, IsInLockingRange(), InitLockHander() (+12 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), Perpetuum.Services.MarketEngine, RemoveAll(), MarketHelper(), CheckBuyOrderCounts(), CreatePlasmaBuyOrdersOnExistingGammaBases() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, DoChange(), CheckPvpState(), CheckPlayerState(), CheckFieldTerminalRange(), OnCompleted(), GetContainer() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, Perpetuum, SendByCorporationRole(), SendToAccount(), ProcessMessageQueue(), SendToOnlineCharacters(), SendToCharacters() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, HasSteamApp(), DateTime(), GetSteamIdAsString(), GetSteamId(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_BUserIsVacBanned() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), SendPacketToLooters(), lock(), OnEnterZone(), AddLoot() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, GetRemoteChannel(), BandwidthHandler(), foreach(), CloseAllChannels(), Update(), ProcessNewChannels() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): Mission.cs, CollectMyTargets(), foreach(), Filter(), CheckRequiredStandingsToOtherAlliances(), GetPossibleSuccessorMissionIds(), GenerateMyDictionary(), GetHitMitigationBonus() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, GetGenericMappingAsync(), CreatePortMapAsync(), GetAllMappingsAsync(), DeletePortMapAsync(), GetExternalIPAsync(), UpnpNatDevice() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, IsMember(), HasRole(), if(), GetOnlineMembers(), ToDictionary(), RemoveMember() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, CalculateEp(), AddProperty(), AcceptVisitor(), DoHarvesting(), ConsumeAmmo(), CreateBeam() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), Clone(), Commit(), CheckKillDistance(), action(), Perpetuum.Zones.Terrains, ProcessAll() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckRangeToOtherBases(), using(), PushPlayersFromPosition(), LogDockingBaseLoot(), return(), InsertPBSLog(), GetCapsuleDefinitionByPBSObjectDefinition() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, Perpetuum.Zones.PBS.HighwayNode, return(), TryCollectCoreConsumption(), ToDictionary(), OnUpdate(), OnDead(), OnOnlineStatusChanged() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, foreach(), CheckEnablerExtensionsAndThrowIfFailed(), catch(), Unpack(), using(), UnpackMany() (+11 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, DeleteAll(), Get(), GetAll(), Update(), IsEmpty() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Ratio(), Normalize(), Min(), Max(), Perpetuum, ToInt(), while() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, RemoveDespawnEffect(), IUnitDespawnHelper, if(), Perpetuum.Units, Update(), UnitDespawnerCanApplyEffect() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToString(), ToDictionary(), Timeout(), SaveToDb(), SendUpdateToClient(), return() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddBeamAssignmentAsync(), AddAggregateValuesAsync(), AddDefinitionConfigAsync(), AddEnablerExtensionsAsync(), AddItemResearchLevelsAsync(), AddEntityDefaultsMergeAsync() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): Npc.cs, for(), foreach(), GetDebugInfo(), GetTagger(), using(), UpdateVisibility(), ShouldFlee() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, SpawnRandom(), ToString(), ResetSpawnTimer(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzoneGroup() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithEmpty(), ToCharacter(), ToClient(), ToOnlineCharacters(), ToAll(), Send(), ToAccount() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, LoadMineralNodes(), IsNPCSpawningOre(), MineralLayer(), MineralNode(), RemoveNode(), OnNodeUpdated(), OnNodeExpired() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, Clear(), Check(), PlantInfo, IsWallInLastFewStates(), IsPlantOnMaximumState(), Perpetuum.Zones.Terrains.Materials.Plants (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, DoDespawnAction(), ApplyDespawn(), OnPlayerAddToZone(), IsSameZone(), if(), IStrongholdPlayerStateManager (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), UpdateState(), Perpetuum.Services.EventServices.EventProcessors, SapStateAnnouncer(), IsUpdatable(), Strip() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneSourceChanged(), OnCloneHeadChanged(), OnCloneLegChanged(), OnCloneInventoryChanged(), SaveAsync(), SeedTranslations(), NewRobotDialogViewModel() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapDefinition(), WithWinnerCorp(), WithSapEntityID(), WithOverrideRelations(), StabilityAffectBuilder(), WithOutpost() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, SendReportToMissionEngine(), OnPresenceExpired(), Perpetuum.Services.MissionEngine.MissionTargets, OnTargetComplete(), IZoneMissionTarget, IsEveryNTurn(), IsZoneOrPositionValid() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), ToString(), ReadAllBytes(), ReadAllText(), ReadAllLines(), MoveFile() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Enter(), BaseAI(), if(), FillModuleActivators(), GetPrimaryTerrainLock(), foreach() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickCategoryLeg_Click(), PickCategoryInventory_Click(), PickCategoryHead_Click(), PickCategoryChassis_Click(), PickAttributeMain_Click() (+10 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, if(), HasPath(), GetNeighbors(), foreach(), while(), OnPathFinderDebug() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogOpen(), HandleSparkTeleportDevice(), if(), LogActivation(), Perpetuum.RequestHandlers, UseLotteryItem() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnUpdate(), if(), OnActiveCycle(), GetKickStartCoreRatio(), WarmUpCycleWork(), PostCoreSubtract(), ToActiveState() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, AddProperty(), AcceptVisitor(), if(), CreateAndConfigureRcu(), HasFreeBandwidthFor(), GetSpawnPosition() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, DeleteAll(), Add(), CreateLootItemFromRecord(), Delete(), LootItemRepository (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Perpetuum.Zones.NpcSystem.AI, HasLineOfSight(), HasScreeningFriendly(), IsValidSupportPosition(), for(), Update(), ToHomeAI() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): Container.cs, RelocateItems(), if(), ReloadItems(), RelocateItem(), return(), Save(), using() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateAllRewards(), CalculateEstimation(), CalculateFinalReward(), Init(), foreach(), CollectStandingChanges() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, AspMvcAreaAttribute(), AspMvcActionAttribute(), HtmlElementAttributesAttribute(), BaseTypeRequiredAttribute(), ContractAnnotationAttribute(), HtmlAttributeValueAttribute() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), ProductionLogList(), Perpetuum.Services.ProductionEngine, ProcessComponentRequirement(), ProductionLogInsert(), LoadFacilityEidsFromActiveZones(), InsertComponentToSql() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, RemoveRow(), TryAddNew(), TranslatedName(), OpenNewRobotDialogAsync(), OnSelectedCategoryNodeChanged(), OpenNewItemDialogAsync(), OnSelectedRowChanged() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, return(), RealMaxSlotsPerCharacter(), if(), QueryPrices(), Perpetuum.Services.ProductionEngine.Facilities, GetRepairPrice() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): Market.cs, AddCentralBank(), if(), ForceInsertAveragePrice(), GetTaxChangeLogger(), GetDockingBase(), return(), using() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), while(), VisitBlurTerraformingOperation(), TerraformingOperationVisitor, TryDoOperationAndCheckAffectedBySlope(), tileAction(), ProduceDirection() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Perpetuum.EntityFramework, LoadByOwner(), LoadTree(), LoadRawTree(), Insert(), GetFirstLevelChildrenByOwner() (+9 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, GenerateHeat(), DrillMineralEventInfo(), for(), foreach(), DoExtractMinerals(), while() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, if(), Factory(), GetMarket(), GetBaseEid(), GetValidModifyInfo(), ReturnMarketItem() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnPresenceExpired(), OnFlockAllMembersDead(), OnFlockRemoved(), OnFlockAdded(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ContainsIgnoreCase(), CancelAfter(), Delay(), GetXmlElementText(), Open.Nat.Utils, LogError(), LogInfo() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, CreateNpcLootInfoFromRecord(), Perpetuum.Services.Looting, LootGeneratorItemInfo(), LoadFlockLootInfosFromDb(), LoadNpcLootInfosFromDb(), LoadIntrusionLootInfos() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), GenerateNewFlagsMap(), for(), DrawStringTopLeft(), foreach(), DrawPassableInGreen(), CreateTeleportDecorMaps() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetQuantity(), SetHealth(), SetDamaged(), LootItemBuilder(), if() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, ZoneRelicManager(), Start(), Update(), Stop(), RollNextSpawnTime(), if() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Update(), catch(), AbortMissionByRequest(), ServerAddsParticipant(), SendRunningMissionList(), RunningMissionList() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout(), RemoveExpiredOrphansFromZone(), ReferenceEquals(), RemoveFromZone(), Equals(), CleanValidSessions() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_harvest_plant() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): Flock.cs, ToString(), Update(), ToDictionary(), SpawnAllMembers(), RemoveAllMembersFromZone(), SpawnOriginSelector(), Perpetuum.Zones.NpcSystem.Flocks (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnAction(), DrillMineralEventInfo(), CreateBeam(), GenerateHeat(), Extract(), OnGathererMaterial(), Perpetuum.Modules (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, IsHostilePlayer(), IsFriendly(), IsHostile(), IsHostileFor(), OnAggression(), Perpetuum.Zones.RemoteControl (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetAmountByType(), CountSelectableSpots(), CreateFromSpot(), FromRecord(), LoadByZoneId(), GetTerminalSpotsFromZone(), GetStaticObjectsFromZone() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ForEachInCube(), CleanPlantOnTile(), DamageWall(), for(), Check(), ValidateTile(), SetPlantInfo() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, using(), SetTurretType(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), OnUpdate(), OnUnitLockStateChanged() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), Perpetuum, NextTimeSpan(), return(), NextLong(), NextFloat() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetItemName(), Perpetuum.Containers, SetAllowDelete(), PerpetuumException(), IsDeleteAllowed(), ClearAssignmentId(), GetItems() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), GetActiveReinforcments(), GetNextWave(), GetHomePos(), FindSpawnPosition() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), SetRegistration(), UpdateValidUntil(), UpdateOwnerToSql(), Rent(), OnCreateTerraformProject(), ReadBody() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Perpetuum.Zones.PBS.EffectNodes, WriteLog(), Update(), OnUpdate(), if(), OnEnterZone() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, WriteAllBytes(), WriteAllLines(), Perpetuum.IO, ReadAllLines(), MoveFile(), ReadAllBytes() (+8 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, GetCurrentWeather(), for(), Perpetuum.Services.Weather, if(), OnSubscribe(), GetRandomWeather() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, OnFilterTextChanged(), OnIsLoadingChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ValidateGenxy(), Save(), ReloadAsync() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, FlocksViewModel(), catch(), TryAddNew(), SaveAll(), RemoveSelected(), ResolveEntityName(), ResolvePresenceName() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeactivate(), BuildActivate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildUpdate(), BuildUpdateLeaderboardReward(), BuildUpdateObjective() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), Perpetuum, exceptionFactory(), Guard(), ThrowIfNullOrEmpty(), ThrowIfNotNull() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), if(), GetHomePos(), GetNextWave(), SapAttackerSpawner() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendInt(), AppendByte(), Reset(), Perpetuum.Zones, PutInt(), Packet() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, IsValidPos(), GetRelicCount(), GetRelicListDictionary(), IsSpawnTooClose(), GetNextRelicType(), catch(), ForceSpawnRelicAt() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadActivityRatesAsync(), LoadActiveLast7DaysAsync(), LoadLeaderboardRewardsAsync(), LoadObjectiveCompletionAsync(), LoadEquipmentSetsAsync(), LoadAvgPointsPerDayAsync(), LoadTop10LeaderboardAsync() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), if(), FlushInsertList(), FlushLogInfos(), foreach(), RunTestParallel() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, A_reported_keyword_can_be_found_in_the_original_string(), A_keyword_no_list_could_have_predicted_is_reported(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), Keywords_that_still_carry_meaning_are_reported_too(), Perpetuum.Tests.Unit, Keyword_matching_ignores_case() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, while(), OnDeleteClick(), InitializeComponent(), OnNewClick(), OnDiscardClick(), Perpetuum.AdminTool.Views (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Perpetuum.Zones.Effects, EnableModifiers(), Factory(), WithDurationModifier(), WithCorporationEid(), SetType(), WithCorePerTick() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), if(), EntityRepository(), Load(), GetFirstLevelChildren_(), BuildTreeFromList() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): Gate.cs, Save(), Perpetuum.Zones.Gates, PerpetuumException(), Rename(), GetDebugInfo(), AcceptVisitor(), UseItem() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, EntityDefaultReader(), CountNonEnabledDefinitions(), TryGet(), LoadDefinitionConfigs(), LoadAll(), Init() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, SparkTeleportHelper(), GetSparkTeleportDescriptionInfos(), GetCostFromSparkTeleports(), GetCostFromDescriptions(), GetMaxSparkTeleportCount(), GetCommon() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSpawner(), RandomPresence(), OnFlockAllMembersDead(), LoadFlocks() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Update(), return(), Stop(), Start(), ProductionManager(), Perpetuum.Services.ProductionEngine (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Strip(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), IsUpdatable(), GetStateMessage(), foreach(), GetNpcName() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, GetLines(), Clamp(), IsAttributeName(), if(), RemoveSpecialCharacters(), IsNickAllowedForPlayers() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetUnlockedSparkData(), GetUnlockedSpark(), GetSpark(), GetActiveSparkId(), Perpetuum.Services.Sparks, ResetSparks(), SendSparksList() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, while(), lock(), Perpetuum.RequestHandlers.Zone, using(), TryDoOperationAndCheckAffectedBySlope(), HandleRequest(), for() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteFloatBytes(), writeAction(), WriteArray(), WriteDecimal(), WriteEscapedString(), WriteString(), WriteInteger() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), OnUpdate(), SetDespawnTime(), SetCooldownInterval(), Perpetuum.Zones.Teleporting, CheckDeploymentAndThrow() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, SetDespawnTime(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators, GetTargetsByPosition(), CheckDeploymentAndThrow() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, IZoneUnitService, AddUserUnit(), GetAll(), if(), ZoneUnitServiceFactory(), RemoveDefaultUnit() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, SetMany(), SetAll(), Set(), return(), while(), Any() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), RemoveFromZone(), ToDebugDictionary(), Perpetuum.Services.Relics, isLifeSpanExpired(), Init(), GetRelicInfo() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), ProcessNewEffects(), ProcessExpiredEffects(), RemoveEffectByToken(), GetEffectsByType(), GetEffectByToken(), EffectPropertyUpdateHelper (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, ReloadAsync(), QueueSave(), Perpetuum.AdminTool.ViewModels, RecalculateNowAsync(), OnIsLoadingChanged(), if() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, switch(), OnAction(), OnError(), Perpetuum.Modules, ConsumeAmmo(), BlobEmissionProperty() (+7 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, AddEffect(), OnEnterZone(), GetEffects(), foreach(), InitCollection(), if() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), UpdateDecorSql(), DeleteDecorSql(), DecorObjectsToDictionary(), DeleteDecor(), SpreadDecorChanges() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), SpawnFlock(), CreateWaveState(), CreateDelayState(), CreatePortalState() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, if(), CreateBeam(), BlurTerraformingOperation(), GetTerraformingOperation(), ConsumeAmmo(), switch() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Perpetuum.Zones.Teleporting, Build(), if(), Factory(), SetTargetRange(), UseTimeout(), SetListable() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): Egg.cs, CheckSummoners(), AcceptVisitor(), StartProgressBar(), Validate(), UseItem(), RemoveSummoner(), SendBeamToPlayer() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, RemoveMember(), Perpetuum.Groups.Gangs, PerpetuumException(), SetRole(), ChangeLeader(), JoinMember() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetFaction(), CreateRelicInfoFromRecord(), GetByIDFromDB(), GetByNameFromDB(), GetEP(), SetPosition() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), OnRemovedFromZone(), Perpetuum.Units.FieldTerminals, ToDictionary(), SendInfoToCharacter(), if() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): Area.cs, AddBorder(), ToString(), Point(), Perpetuum, IntersectsWith(), Position(), GetPositions() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Perpetuum.Groups.Alliances, PrivateAlliance, return(), GetByCorporation(), Create(), DefaultAlliance (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfo(), HasPosition(), Position(), Perpetuum.Services.Relics, if(), GetRate() (+6 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, for(), CategoryFlagsMask(), TrySerialize(), while(), ToInt(), RobotTemplateEditorViewModel(), OnHeadDefinitionChanged() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), StandingRepository, GetStandingForCharacter(), InsertStandingLog(), GetAll(), InsertOrUpdate() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WaitForStop(), WriteCommandsToFile(), TerrainFactory(), TryInitUpnp(), using(), Start(), InvalidOperationException() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveMember(), Perpetuum.AdminTool.ViewModels, OnSelectedSetChanged(), ReloadAsync(), OnThresholdPropertyChanged(), RenameSet(), EquipmentSetsViewModel() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Perpetuum.Services.Channels, IsMember(), Update(), Delete(), ChannelMember(), ChannelMemberRepository (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetGoodiePacks(), CreateItems(), GetAll(), Activate(), LoadRedeemableItemById(), GetNonRedeemedCampaignIds(), Perpetuum.Services.Relay (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, The_default_timeout_is_thirty_seconds(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Timeout_is_propagated_to_the_command(), Perpetuum.Tests.Unit, ExecuteScalar_returns_the_first_column_of_the_first_row(), Parameters_are_passed_through_by_name() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddObjective(), Perpetuum.Services.Channels.ChatCommands, SeasonAddLeaderboard(), SeasonActivate(), SeasonInfo(), SeasonDeactivate(), SeasonCreate() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), TryGet(), ToDictionary(), CalculateVolume(), EntityDefault(), if() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnAddLanguageClick(), foreach(), InitializeComponent(), OnAddKeyClick(), Perpetuum.AdminTool.Views, OnSaveClick(), OnVmPropertyChanged() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, UpdateCleanDamages(), ModifyOptimalRange(), Perpetuum.Modules.Weapons, UpdateAllProperties(), Initialize(), GetPropertyModifier() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, NormalizeNoise(), IsValid(), KeepOutDist(), MineralNodeGeneratorBase(), IsKeepOutMaterial(), IsInRangeOfBaseOrTeleports(), CreateMineralNode() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnFilterTextChanged(), catch(), MatchesFilter(), NpcLootViewModel(), ResolveName(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, RobotTemplateRelationsViewModel(), SaveAll(), TryAddNew(), ResolveTemplateName(), OnFilterTextChanged(), MatchesFilter(), catch() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, StandingInfo(), Init(), Remove(), ReloadStandingForCharacter(), Perpetuum.Services.Standing, WriteStandingLog(), TryGetStanding() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, OnConnectionAccepted(), Get(), foreach(), IsOnline(), Contains(), catch(), switch() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ActiveWork(), ActiveEnergyState(), OnEffectChanged(), if(), OnApplyEffect(), Init(), Enter() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, return(), PathFinderNodePassableHandler(), Perpetuum.PathFinders, PathFinderNode(), RegisterDebugHandler(), OnProcessNode() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, GetTrainingDockingBase(), GetStationService(), LoadUnit(), LoadUnitOrThrow(), foreach(), GetPublicContainer() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository, USING(), for(), public(), return(), ObjectiveCompletionRow() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, foreach(), ClearFlocks(), for(), CreateAndAddFlock() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, if(), GravelRepository(), GravelLayer(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalationInfo, EscalatingFlocksReader, EscalatingPresenceFlockSelector(), if(), GetMaxLevelForPresence(), IEscalatingPresenceFlockSelector (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), InsertOrThrow(), Perpetuum.Zones.Scanning.Results, MoveToFolderById(), MineralScanResultRepository(), Get() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, SelectScreenFriendly(), IsValidCoverPosition(), Point(), Perpetuum.Zones.NpcSystem.AI, IsAtScreenTarget(), FindCoverPosition(), Enter() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, return(), switch(), Perpetuum.Groups.Corporations, AddNewCharacter(), AddMember(), if() (+6 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, RemoveSelected(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, PresencesViewModel(), ReloadAsync(), OnSelectedRowChanged(), SaveAll() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StartShutdown(), StateToDictionary(), StopShutDown(), SendToAll(), HostShutDownManager(), if() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, CheckState(), CheckMessage(), catch(), HandleMessage(), foreach(), GetNextWave(), GetHomePos() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), AnyMissionOfCategotryRunning(), AnyMissionOfCategotryAndLevelRunning(), AnyMissionFromTheListRunning(), AddMissionInProgress(), RemoveMissionInProgress() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, IndexOf(), ExecuteReader(), Perpetuum.Tests.Fakes.Data, ExecuteNonQuery(), FakeDbCommand(), RemoveAt() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, DeletePackage(), AddItem(), BuildEnglishNameMap(), RemoveItem(), SaveNewPackage(), Perpetuum.AdminTool.ViewModels, OnSelectedPackageChanged() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), Perpetuum.AdminTool.ViewModels, nameof(), NewItemDialogViewModel(), OnCloneSourceChanged(), LoadCloneAsync(), CanSave() (+5 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadCorporationInfo(), LoadAllianceRaces(), Perpetuum.Groups.Corporations, GetAllianceName(), GetAllianceEidByCorporationEid(), IsAllianceDefault(), GetMegaCorporationEids() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, DeleteMail(), catch(), return(), ListFolder(), Perpetuum.Services.Mail, OpenMail() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), ScaleComponents(), SpawnRequiredComponentsAdmin(), ToDictionary(), SearchForAvailableComponents(), ProcessComponentRequirement(), GetRequiredComponentsInfo() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), Perpetuum.Robots, OverheatHandler(), lock(), ProcessOverheat(), ItemPropertyModifier() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnError(), OnNext(), OnSubscribe(), Perpetuum.Reactive, Subscribe(), OnCompleted() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, AppendPlayerTopScoresToPacket(), PlayerItemProgress, IsInRangeOf3D(), Perpetuum.Zones.Intrusion, GetItemInfo(), IncrementPlayerScore(), GenerateSpecimenProcessingItemList() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, return(), SmartCreature(), UpdatePseudoThreats(), CallingForHelp(), AddBodyPullThreat(), AddThreat(), RecalculateOptimalCombatRange() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SpreadDecorChanges(), InsertDecorSql(), Perpetuum.Zones.Decors, SampleDecorEnvironment(), Initialize(), foreach() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, if(), ActiveLayer(), catch(), ProcessLayerActions(), Stop(), RunAction() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, if(), LoadAgeBucketsAsync(), EconomyMarketHealthRepository(), LoadBasketAsync(), LoadVelocityAsync(), var() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllianceInfo(), AllianceRoleHistory(), foreach(), AllianceNameOrNickTaken(), GetAllianceEidByFractionString(), IsAnyRole() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, SetTargetFromConfig(), ToString(), ToDictionary(), OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), IsBetterThanOther() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, CreateEntityFromRecord(), GetChildByDefinition(), GetChildrenCount(), Perpetuum.EntityFramework, Update(), LoadRawTree(), GetName() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, ConsumeAmmo(), CalculateValue(), AddProperty(), AddEffectModifier(), UpdateProperty(), MiningProbeAccuracy() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, A_new_connection_has_not_been_silent(), A_connection_that_never_received_anything_reports_no_longest_gap(), Silence_is_reported_against_a_threshold(), ConnectionActivityTests, Perpetuum.Tests.Unit, Silence_is_measured_from_the_last_received_data() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, GetFieldTerminal(), CheckFieldTerminalRange(), CheckCombatState(), CheckPvpState(), CheckContainerType(), InRange() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), UpdateGrid(), Update(), Perpetuum.Zones.Terrains, foreach(), GetVisibleArea() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, CloseUdpClients(), AnalyseReceivedResponse(), catch(), foreach(), Open.Nat.Discovery, Receive() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, SetLoots(), PopRelic(), RemoveFromZone(), SetAlive(), Perpetuum.Services.Relics, IsAlive() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, ReleaseSessionMappings(), NatDeviceNotFoundException(), ReleaseAll(), Open.Nat, NatDiscoverer, RenewMappings() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): Area.cs, Area(), SqrDistance(), Slice(), Union(), Intersect(), if(), Distance() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, catch(), SendMessageToAll(), ZoneSetTilesControl(), using(), LockOrUnlockZoneLayers(), SwitchZoneDegrade(), foreach() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateBeam(), builderAction(), CreateAlignedDebugBeam(), CreateBeams(), CreateDebugBeam(), if() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, IsWalkableForNpc(), Position(), SaveLayers(), if(), GetPassablePositionFromDb() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, if(), ItemPropertyModifier(), AcceptVisitor(), foreach(), AddProperty(), OnStateChanged() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, foreach(), GetAll(), CompressNodeValues(), Delete(), DecompressNodeValues(), NullMineralNodeRepository (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, ReceiveCallback(), Send(), StartSending(), switch(), OnDisconnected(), Dispose() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, ForceQuit(), Perpetuum.Tests.Fakes.Sessions, FakeSession(), HandleLocalRequest(), DeselectCharacter(), Start() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadOrdersAsync(), LoadDerivedMaterialsAsync(), LoadCoveredMaterialsAsync(), LoadNicFlowAsync(), LoadGatherBreakdownAsync(), LoadConfigAsync(), foreach() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), IsValidPosition(), UpdateCorporation(), ToWorldPosition(), Perpetuum.Zones, FindWalkableArea(), DoAoeDamage() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, DoBeams(), CollectMissionSpots(), ArgumentOutOfRangeException(), DisplayMissionSpotsProcess(), Update(), Perpetuum.Services.MissionEngine (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, if(), foreach(), HardcodedLookUp(), Factory(), GetCharacterWizardInfo(), DoTeleport() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), IsWithinRangeOf2D(), Position(), Point(), TotalDistance2D(), if(), Equals() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, QueueSaveBasketItem(), RefreshAsync(), RemoveBasketItem(), Perpetuum.AdminTool.ViewModels, foreach(), OnIsLoadingChanged() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), Perpetuum, IsCategory(), IsUniqueCategoryFlags(), IsCategoryExists(), IsAny() (+5 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRelatedTemplate(), GetRandomDummyDecoyOthers(), FilterByRaceID(), FilterByMissionLevel(), GetRandomIndustrialNpc(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, AcceptVisitor(), ModifyCycleTime(), Ammo, if(), GetParentRobot(), GetParentModule() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, ToDictionary(), OnUpdate(), TryCollectCoreConsumption(), Perpetuum.Zones.PBS.ProductionNodes, IsContributing(), GetDebugInfo(), CreateWarmUpEnergyState() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, Open.Nat, GetAllMappingsAsync(), GetExternalIPAsync(), GetSpecificMappingAsync(), if(), Touch(), UnregisterMapping() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, IEntityDefaultReader, Perpetuum.EntityFramework, GetDefinitionsByCategoryFlag(), TryGet(), GetByName(), GetAll() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionStandingChange(), FromRecord(), MissionReward(), MissionProgressUpdate, MissionIssuer(), Perpetuum.Services.MissionEngine.Missions (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Kill(), GetWallHealerRadius(), IsMedicineLeft(), Initialize(), HealWallsInRadius(), WallHealer, OnUpdate() (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, return(), values(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), Get(), GetOrThrow() (+4 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, return(), TypedParameter(), Stop(), InitRelayManager(), foreach(), InitGame(), InitContainer() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadTotalNicAsync(), EconomyMoneySupplyRepository(), LoadTop10CorpAsync(), LoadIdleNicAsync() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, GetGangByMember(), ChangeLeader(), CreateGang(), DisbandGang(), GetGang(), RemoveMember() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, ArgumentOutOfRangeException(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord(), DrawOneCategory(), MissionTargetSuccessLogEntry, DrawMissionTargetLog(), switch() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailBeginTutorial(), SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail, using(), MoveToFolder(), NewMailCount(), DeleteMail() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, PauseProduction(), GetAll(), foreach(), if(), GetAllByFacility(), ProductionInProgressRepository(), ResumeProduction() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Distance(), GetNearestPoint(), GetNonDiagonalNeighbours(), IsInRange(), FloodFill(), return(), Perpetuum (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CalculateCost(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, while(), IsRoamingPosition(), for(), Distance() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), UnitStates(), SetFlag(), Unit, HasFlag(), Perpetuum.Units (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), return(), ToString(), ToDictionary(), InsertToDb(), GetAsUnit(), DeleteFromDb() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), ReloadItems(), SetLogging(), OnLoadFromDb(), CorporateHangarFolder, AddItem() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), if(), Perpetuum.RequestHandlers.Zone.Containers, UnequipAmmo, HandleRequest(), CheckFieldTerminalRange() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Factory(), Update(), FeedbackTypeSelector, Perpetuum.Zones.Terrains.Terraforming, switch(), Point(), VisitSingleTileTerraformingOperation() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): Damage.cs, Build(), IDamageBuilder, DamageInfo(), foreach(), DamageBuilder, Damage(), CalculatePlantDamages() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, Visit(), InfoBuilder(), if(), GetEntityDefaults(), Build() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Clear(), StackFSM, while(), Push(), DirectClear(), Perpetuum.StateMachines (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, PresencesView(), while(), OnShowFlocksClick(), OnRemoveClick(), InitializeComponent() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordsToDictionary(), GetStepper(), Perpetuum.Data, IsDBNull(), GetValue(), DataRecordStepper(), Contains() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetBuildingsDictionaryForCharacter(), IsAnyConstructibleWithinRadius2D(), GetUnitOrThrow(), GetStaticUnits(), GetUnits(), GetUnitsWithinRange2D(), GetTeleportColumns() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers(), ToString(), HasActivePresence(), GetActivePresence(), GetAllActivePresences() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RealMaxSlotsPerCharacter(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), GetMaterialExtensionBonus(), Refinery (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, ProcessQueue(), foreach(), Factory(), EnqueuePlayer(), Perpetuum.Zones, GetQueueInfoDictionary(), catch() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Perpetuum.Network, if(), OnReceived(), Connect(), EnqueueCompletionSource(), SendAsync() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnEnterZone(), GetConstructionRadius(), CheckDefinitionRelatedConditionsOrThrow(), Initialize(), OnDead(), OnSummonSuccess(), using() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, Serialize(), ServerInfoManager(), SaveServerInfoToDb(), Perpetuum.Services.Relay, Deserialize() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, MineralConfiguration, IMineralConfiguration, if(), IMineralConfigurationReader, foreach(), return() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Perpetuum.Collections.Spatial, if(), while(), Grid(), GetCellCoordIndex(), FloodFill() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, OnUnitLockStateChanged(), IsHostilePlayer(), IsHostileFor(), OnAggression(), IsDetected(), UpdateVisibility(), Perpetuum.Zones.RemoteControl (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToDebugString(), IsRelated(), Perpetuum.Items, foreach(), ItemProperty(), ToString(), UpdateIfRelated() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Perpetuum.Zones.PBS, PBSTerritorialVisibilityHelper(), SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), OnSave(), NetworkMapVisibility() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Extension(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), GetExtensionPrerequireTree(), GetExtensionName(), GetExtensionIDByName(), Perpetuum.Services.ExtensionService (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), Stop(), SendPacket(), SendTerrainData(), ResetLogoutTimer(), CancelLogout() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Update(), Use(), IsInAlarmSwitchRange(), catch(), GetUseResult() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdatePlayerVisibility(), Perpetuum.Units, UpdateVisibility(), IsVisible(), GetVisibleUnits(), IsInRangeOf3D() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), UnstackAmount, using(), CheckContainerType() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Update(), TakeSnapshotAsync(), TakeSnapshot(), Start(), EconomySnapshotService, if() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetRenewRequired(), SetupEffect(), RemoveEffect(), Update(), Perpetuum.Modules.EffectModules, ApplyEffect() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Beam(), WithType(), WithVisibility(), WithTarget(), WithSource(), IBeamBuilder, Perpetuum.Zones.Beams (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToCharacters(), SendToClient(), SendToOnlineCharacters(), SendToCharacter(), SendToAccount(), ICorporationMessageSender (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildUpsertThreshold(), BuildRenameSet(), BuildInsertMember(), BuildDeleteThreshold(), BuildInsertSet(), BuildDeleteMember() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, if(), Clear(), Contains(), foreach(), GetMostValuableTarget(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TargetSelectionValidator(), TwoPointIslandValidator(), ValidateSelectedPoints(), ITargetSelectionValidator, if(), CreateValidator() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), if(), HandleRequest(), ChangeAmmo(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeamIfVisible(), SendPacket(), Stop(), SendTerrainData(), IZoneSession, CancelLogout() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), TrySpawnRift(), Perpetuum.Services.RiftSystem, foreach(), IN(), GetExclusionCategories(), GetDestinations() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToString(), ToDictionary(), Update(), RemoveFlock(), OnFlockNpcCreated(), CreateFlock(), FlockFactory() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, GetParentDockingBase(), AddItem(), CorporationHangarRentInfo, GetCorporationHangarRentInfo(), AcceptVisitor(), ToDictionary() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, NextWaveReady(), IsLocalRadiusClearForBase(), foreach(), IsValidSpawnPosition(), FindSpawnPosition(), RunTask(), SetSpawnDelay() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, OnDeviceDead(), GetRegisteredCharacters(), GetProbeInfo(), IsAllProbesVisible(), if(), SendDeviceCreated(), SendDeviceDead() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, if(), catch(), InsurancePriceRefreshService, Perpetuum.Services.Insurance, Refresh(), Update() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToDictionary(), ToString(), Perpetuum.Services.MissionEngine.Missions, Init(), foreach(), if() (+4 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToHomeAI(), FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, ShouldStopFleeing(), Enter(), ToAggressorAI(), ComputeRetreatDestination() (+3 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, Perpetuum.EntityFramework, CompareTo(), GetHashCode(), Equals(), if(), ToDictionary() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetForZone(), CreateZoneRiftConfigFromRecord(), ZoneRiftConfigRepository(), ZoneRiftConfig(), GetMaxLevel(), Perpetuum.Services.RiftSystem (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), PostCoreSubtract(), GetDebugInfo(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.PBS.ArmorRepairers, CreateWarmUpEnergyState() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildUpdatePackage(), BuildInsertPackageItem(), BuildDeletePackageItem(), BuildInsertPackage(), BuildInsertPackageWithItems(), RawSqlChange() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, RoutineNames(), while(), StoredProcedureConformanceTests, Perpetuum.Tests.Integration.Schema, Every_documented_function_exists(), DocumentedNames() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, lock(), foreach(), Install(), if(), RowsAffectedFor(), WhenNonQuery() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadAsync(), LoadInsuranceCoverageAsync(), LoadNicOutLast30Async(), LoadActivePlayerCountAsync(), LoadRawmatLast30Async(), while() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemsFromDictionary(), BuildComponents(), ItemScoreSum(), CreateFromDictionary(), OnValidate(), ToDictionary(), RobotTemplateFactory() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, ToString(), FindSpawnPosition(), foreach(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), while(), TryGetMinSlope() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): Module.cs, AcceptVisitor(), SimulateRobotPropertyModifiers(), GetPropertyModifiers(), GetPropertyModifier(), Perpetuum.Modules, ParentIsPlayer(), BuildModuleInfoPacket() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToDictionary(), ZoneMissionTarget(), ToString(), if(), AttachToUnit(), DropLootFromSecondaryDefinitionToZone(), foreach() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): Presence.cs, if(), AddFlock(), CreateAndAddFlock(), foreach(), CreateAndAddFlocks(), OnFlockAdded(), OnFlockRemoved() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsInRangeOf3D(), Perpetuum.Zones.RemoteControl, IsQualifyingTarget(), UpdateVisibility(), UpdateUnitVisibility(), if() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), Visit(), if(), ContainerScanner(), ContainerScannerModule (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CorporationTechTreeLogger(), CharacterTechTreeLogger(), GetLogEventRecords(), Perpetuum.Log (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): SAP.cs, AppendTopScoresToPacket(), SAPPlayerInfo(), foreach(), ExtendTimerOnce(), if(), OnRemove(), OnTakeOver() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetAll(), CharacterExtensionCollection(), foreach(), if(), SelectById(), Perpetuum.Services.ExtensionService (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), OnCancelClick(), OnSaveClick(), InitializeComponent(), OnTestClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, foreach(), ComputeChanges(), if(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), BuildStatChanges() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, if(), SerializeObject(), switch(), ConvertIntArray(), ConvertFloat(), converter(), ConvertInt() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Add(), foreach(), Perpetuum.Zones.Beams, OnSubscribe(), if(), Clear() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetReputationFor(), WriteStandingLog(), TryGetStanding(), ReloadStandingForCharacter(), GetStandingLogs(), GetStandingsList() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnReloadClick(), if(), InitializeComponent() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, CombatLogger(), catch(), Factory(), Log(), Expired(), if() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Tile, ToPosition(), ToDictionary(), FromDictionary(), Position(), ListEnvironmentDescriptions(), CollectEnvironmentData() (+3 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, CreateUdpClients(), BuildUpnpNatDeviceInfo(), lock(), switch(), ReadXmlResponse(), Open.Nat.Upnp, IsValidControllerService() (+3 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PlantHarvester(), return(), switch(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), Factory() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Deploy(), CountNonDiagonalPlants(), catch(), using(), PerpetuumException(), Perpetuum.Zones.PlantTools, return() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, while(), StartServer(), Perpetuum.ServerService2, if(), ServerStart(), PerpetuumServerService2() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Init(), FromRecord(), ContainerLocator, DeleteFromDb(), GetIssuerCorporationByCategory(), Perpetuum.Services.MissionEngine.MissionStructures, ToString() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, GetHighestContainerAccess(), CleanUpCharacterPBSRoles(), CleanUpHangarAccess(), ClearRole(), HasRole(), Perpetuum.Groups.Corporations, IsAnyRole() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpSearcher(), PmpNatDevice(), IsSearchAddress(), Discover(), catch(), if() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, GetOrAddHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), foreach(), if(), ThreatManager (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Start(), SubmitMore(), using(), Update(), Perpetuum.Zones.PBS, Factory(), IsPointWithinRange() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, return(), Update(), PerpetuumException(), Insert(), GetAll(), GetAccessLevel(), GetBySteamId() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, if(), Extension(), Equals(), GetHashCode(), FromDbDataRecord(), ToDictionary() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetPricePerSecond(), CreateSystemStorage(), foreach(), GetDockingBase(), CheckFacilitySlots(), return(), if() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Delete(), Perpetuum.Services.Standing, IStandingRepository, GetStandingLogs(), InsertStandingLog(), InsertOrUpdate() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, CreateRelicZoneConfigFromRecord(), RelicZoneConfigReader(), GetZoneConfig(), RelicZoneConfig(), Perpetuum.Services.Relics, GetZoneRelicConfiguration() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TryInvokeStrategy(), TargetWithinOptimal(), TargetClosest(), TargetRandom(), TargetPropagatedPrimary(), TargetMostHatedOrClosest(), Perpetuum.Zones.NpcSystem.TargettingStrategies (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), ToRetreatIndustrialDroneAI(), ToAggressorAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Update(), UpdateMemberRole(), UpdateLeader(), Insert(), Get(), GetAll(), GetGangIDByMember() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnAddStatClick(), OnDeleteEntityClick(), OnPickCategoryClick(), InitializeComponent(), OnDiscardClick(), Perpetuum.AdminTool.Views, while() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AddToDictionary(), Add(), Perpetuum.Items, ArgumentOutOfRangeException(), Multiply(), NormalizeExtensionBonus(), AppendToPacket() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Perpetuum.Services.Channels, MemberLeft(), TopicChanged(), if(), ChannelLogger(), ChannelLoggerFactory() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), RemoveProcess(), IProcessManager, RemoveFirstProcess(), Perpetuum.Threading.Process, AddProcess() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, AddProperty(), ActiveModule(), SendModuleStateToPlayer(), ModifyValueByOptimalRange(), IsInRange(), if(), HandleOffensivePVPCheck() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnRemovedFromZone(), if(), Perpetuum.Zones.Teleporting, OnEnterZone(), AcceptVisitor() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, foreach(), GetGenerators(), for(), Generate(), Perpetuum.Services.Looting, LootGenerator() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, OnBeforeRemovedFromZone(), IsHostilePlayer(), AddThreat(), RemoveFromZone(), Scoop(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, WriteReportByType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GetColorBySpotType(), if(), switch(), foreach() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, Initialize(), RemoveComponent(), UpdateCategory(), LoadFromClone(), if() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), Summoner(), Update(), if(), OnSummonSuccess(), Exit(), Enter() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), CalculateHashCode(), foreach(), while(), Perpetuum.Data, Update() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Delete(), Update(), Perpetuum.Services.Channels, Insert(), HasMembers(), GetAllByCharacter() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, OnEffectChanged(), foreach(), ContainsToken(), if(), EffectHandler(), ContainsEffect(), Update() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, Perpetuum.Services.Relics, if(), MakeRelic(), OutpostRelicManager(), GetNextRelicType(), FindRelicPosition() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, An_ordinary_login_reports_no_ghost_at_all(), A_stale_login_still_holding_its_session_is_reported_with_its_silence(), A_stale_login_with_no_session_behind_it_is_reported_as_a_flag_left_set(), TestSignInHandler(), StaleLoginReportingTests(), private() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, OnAction(), NoxModule(), OnError(), if(), ConsumePlasma() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), CanTransfer(), CanPayOut(), GetMemberRole(), CancelAllCorporationOrders(), return(), PrivateCorporation() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, DoSiegeCorporationSharePayOutAsync(), AddOwnerIncome(), catch(), DoSiegeCorporationSharePayOut(), IntrusionHelper, using() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Update(), Perpetuum.Threading.Process, Start(), Stop(), foreach(), AnonymousProcess() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ComputeDistrict(), Area(), Perpetuum.Collections.Spatial, FromXY(), GetHashCode(), IsNeighbouring(), GetNeighbours() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), Update(), Perpetuum.Zones.Blobs, UpdateBlob(), if(), BlobHandler() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, if(), OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), OnPropertyChanged(), GetEnumerator() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, ToCompositeProcess(), Perpetuum.Threading.Process, TimedProcess(), ToAsync(), if(), AsTimed() (+3 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnProcessReceivedRawData(), catch(), if(), Disconnect(), OnHandleSocketException(), Receive(), TcpConnection() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, lock(), Crypt(), Encrypt(), for(), Decrypt(), Rc4() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, BackgroundProcess(), catch(), MarketModifyOrder(), if(), HandleRequest(), using() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ToString(), RemoveFlock(), OnFlockAdded(), OnFlockAllMembersDead(), foreach(), OnSpawned(), OnUpdate() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, if(), PaybackCollateral(), GetLocalPublicContainer(), DeleteFromDb(), PaybackHalfCollateral(), PaybackReward(), TransportAssignment() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, StrongholdPlayerStateManager(), foreach(), Load(), if(), Perpetuum.Bootstrapper.Modules, ZonesModule (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Perpetuum.Data, TransactionScope(), using(), Query(), action(), CreateTransactionAsync() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, for(), GetPlantInfoForClient(), GetSpreadingBasedWinnerPlantType(), GetPlantRule(), foreach(), GetWinnerPlantTypeBasedOnFertility() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Initialize(), AddConfigRow(), HasDuplicateConfigColumns(), foreach(), if(), RemoveConfigRow() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ActiveBonuses(), MissionBonusCollector, ToDictionary(), Perpetuum.Services.MissionEngine.MissionBonusObjects, foreach(), RemoveBonus() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), RobotTemplateRow(), RobotTemplateSnapshot, OnPropertyChanged(), ApplySnapshot(), OnIsQueuedChanged() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), DequeueTerraformingOperations(), AffectedTile(), SendAffectedPositions(), TerraformHandler(), if(), while() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), SparkActivator(), if(), Activate(), Ice(), CreditActivator() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Perpetuum.Tests.Fakes.Sessions, ConfigOnlyAllowAdmins(), FakeRequest(), EnqueueAccount(), Start(), Update() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, TryAdd(), QuadTreeNode(), GetItems(), if(), Perpetuum.Collections.Spatial, GetNodes() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, HasDuplicates(), Perpetuum.AdminTool.NewRobot, foreach(), Initialize(), LoadFromClone(), ExtensionPickItem() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, Perpetuum.AdminTool.Entities, CreateNew(), EntityDefaultRow(), EntityDefaultSnapshot, OnPropertyChanged(), OnIsQueuedChanged() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IReadOnlyRepository, IRepository, Update(), Insert(), Perpetuum, Get() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Build(), if(), ToDictionary(), RelayInfoBuilder(), RelayInfo, Perpetuum.Services.Relay (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnOpenSettingsClick(), Perpetuum.AdminTool.Views, OnLogoutClick(), OnCommitClick(), MainWindow(), catch() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, if(), catch(), foreach(), CleanUp(), using(), Update() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Start(), ProcessQueue(), Perpetuum.Players, StopAndDispose(), Stop(), IsUpdateValid(), EnqueueMove() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Delete(), Get(), DeleteByID(), Perpetuum.Items.Templates, Insert() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, OnUpdate(), IsHostileCorporation(), IsHostile(), WarmUpCoreState(), PBSTurret(), Enter(), ActiveCoreState() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, if(), Vector2(), SqrDistance(), ToPosition(), Position(), Point(), GetNeighbours() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Perpetuum.Tests.Fakes.Data, Open(), Dispose(), ChangeDatabase(), Close(), FakeDbConnection() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ToDictionary(), HandleRequest(), if(), foreach(), Perpetuum.RequestHandlers, LoadAll() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, AuthorizedCorpOfficers(), Perpetuum.Zones.PBS.DockingBases, IsDeconstructAllowed(), Kill(), JoinChannel(), OnUpdate(), OnEnterZone() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, NewItemDialog(), PickAttributeMain_Click(), OnPreviewKeyDown(), Perpetuum.AdminTool.Views, PickCalibrationCategory_Click(), PickCategoryMain_Click(), Close() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Dispose(), Write(), if(), Read(), ReadLock(), Perpetuum.Threading (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, TransferCredit(), Perpetuum.Accounting.Characters, SubtractFromWallet(), CharacterWalletHelper(), GetWallet(), if() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentForDecor(), ZoneExtensions, Perpetuum.Zones, DrawBlockingByDefinition(), BlockingInfo(), CleanEnvironmentByUnit(), CleanBlockingByDefinition() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, foreach(), GenerateFakeInfoByChoosenPosition(), PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), if(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForFetch() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AcceptVisitor(), Perpetuum.Zones.Eggs, Initialize(), OnSummonSuccess(), foreach(), IsHostileFor() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, InitProperties(), GetPropertyModifier(), Perpetuum.Robots, UpdateRelatedProperties(), CheckCpuForModule(), CamouflageBonus(), CamouflageUpdate() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Describe(), if(), IsSet(), foreach(), Bit(), AttributeFlagsCatalog() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): Item.cs, Unstack(), foreach(), GetBasePropertyModifier(), if(), CheckOwnerOnlyCharacterAndThrowIfFailed(), StackTo(), AddPropertiesToDictionary() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlantSeedDeployer(), IsWallConditionsMatch(), for(), CheckNonConcreteAndThrow(), IsPositionValidForPlantingOrThrow(), if() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionRepository(), UpdateActive(), Insert(), if(), GetAll() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, CalculateTime(), foreach(), GetRandomModifier(), BuildReinforcePacket(), if() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), AppendLong(), for(), BinaryStream(), AppendInt(), if(), AppendByte() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, OnConstructionLevelChanged(), if(), ForceDeconstruct(), SetToDeconstruct(), OnOrphanedStateChanged(), SendAttackAlert(), SendNodeUpdate() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, ToString(), UnregisterMapping(), catch(), GetAllMappingsAsync(), Open.Nat.Pmp, GetSpecificMappingAsync(), GetExternalIPAsync() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Dispose(), Beam(), BeamExpiredCallback(), BeamBuilder(), NewBuilder(), Start() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, GetPlayer(), Enter(), AddUnit(), IZone, GetUnit() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnCompletedTransaction(), OnEnlistTransaction(), OnPropertyChanged(), OnSaveToDb(), OnRollbackTransaction(), if(), foreach() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, using(), TryDecrypt(), Perpetuum.Zones, if(), ZoneTicket(), CreateAndEncryptFor() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, SetCurrentTargetOrder(), LoadZoneTargets(), GetRunningMissionsSql(), Init(), foreach(), CreateFromRecord(), Perpetuum.Services.MissionEngine.Missions (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetResultingDefinitionFromCalibrationDefinition(), IsItemResearchable(), IsPrototypeDefinition(), GetProductionPriceModifier(), Perpetuum.Services.ProductionEngine, GetPrototypePair(), GetProductionDuration() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), HandleRequest(), UnpackItems, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), Perpetuum.RequestHandlers.Socials, if(), SocialConfirmPendingFriendRequest, PerpetuumException(), switch() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CharacterFittingPresetRepository(), CorporationFittingPresetRepository(), if(), Sender(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), UpdateProperty(), SetupEffect(), Perpetuum.Modules.EffectModules, if(), AddProperty() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetSlotExtensionBonus(), GetTimeExtensionBonus(), InsuranceQuery(), Perpetuum.Services.ProductionEngine.Facilities, GetInsuranceDays(), GetFeeExtensionBonus(), catch() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), if(), CanApplyEffect(), SetupEffect(), RemoteSensorBoosterModule() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, if(), AddRelicToZone(), foreach(), DoGetRelicListDictionary(), while(), using(), SpawnRelic() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), ObjectiveFilterOption(), foreach(), if(), IsCategoryMatch(), BuildMaterialLists(), catch() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, if(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeAccept(), using() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName, HandleRequest(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Perpetuum.Services.TechTree, Extension(), GetHashCode(), GetEnablerExtension(), CreateFromDataRecord(), Traverse(), while() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), ArtifactRepository(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Load(), InvalidOperationException(), while(), Save(), RemoveRow(), TryAddKey(), TryAddLanguage() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, Perpetuum.Robots, LoadRobotOrThrow(), RobotHelper(), IsSelected(), GetOrLoadRobotForCharacter(), if() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, return(), if(), IsActive(), ProductionLine(), GetDecalibratedEfficiencies(), LoadByProductionId(), CalculateDecalibrationPenalty() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, ExecuteSingleRow(), CommandText(), ExecuteNonQuery(), DbConnectionFactory(), Timeout(), using(), return() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, SetTurretType(), OnBeforeRemovedFromZone(), IsHostileFor(), Save(), OnUpdate(), Perpetuum.Zones.RemoteControl, catch() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Stop(), Update(), while(), Perpetuum.Services.EventServices, Log(), OnMessageReceived(), AttachListener() (+2 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, ExpireWave(), CheckReinforcements(), CheckState(), CheckMessage(), GetNextWave(), GetActiveReinforcments(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnShowAllCategoriesClick(), OnApplyCategoryClick(), InitializeComponent(), OnNewEntityClick(), OnCategoryTreeSelectedItemChanged(), OnReloadClick(), while() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, ClearChildren(), CheckLoadableAmmo(), AddChild(), VisitAmmo(), GetAmmo(), InitAmmo(), UnequipAmmoToContainer() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToDictionary(), Perpetuum.Zones, ZoneConfigurationReader(), ToString(), GetStorage(), GetAll() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, AddVolunteer(), GetVolunteer(), SendVolunteerStatusToMembers(), IVolunteerCEOService, Perpetuum.Groups.Corporations, TakeOverCeoRole() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, Update(), Insert(), if(), Delete() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, foreach(), Flush(), Factory(), FileLogger(), catch(), while() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, IsPublic(), AggregateFieldExtensions(), GetDefaultValue(), GetFormula(), if(), switch() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, if(), HandleRequest(), SetRadiusOnTeleports(), foreach(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), RobotTemplateEditorRepository(), ToInt(), ToIntArray(), LoadAllAsync(), Perpetuum.AdminTool.Templates (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, while(), UpdatePrimaryTarget(), UpdateHostiles(), SetPrimaryUpdateDelay(), ProcessHostiles(), CombatAI(), if() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnError(), GetDamageBuilder(), foreach(), OnAction(), AddProperty(), ModifyValueByReactorRadiation() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonLeaderboardReward, SeasonCharacterPoints, Perpetuum.Services.Seasons, Season, SeasonActivityRate, SeasonPackageItem (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetAll(), GetCommon(), GetAllByCharacter(), GetAllByDockingBase(), Insert(), Update() (+2 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnAddThresholdClick(), EquipmentSetsView(), OnAddMemberClick(), InitializeComponent(), if(), OnReloadClick() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): Layer.cs, CopyFromStreamToArea(), CopyAreaToByteArray(), SetValue(), if(), GetValue(), SetArea(), GetArea() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, action(), CreateUpdateProfiler(), ExecutionTimeOf(), if(), Profiler, return() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): Flock.cs, LootGenerator(), if(), Log(), OnAllMembersDead(), OnNpcCreated(), Flock(), AddMember() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, OnTick(), GetTargets(), CorporationEffect, if(), OnRemoved(), SetupEffect() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), Perpetuum.AdminTool.NewItem, foreach(), LoadFromClone(), Initialize(), AddAggModRow() (+2 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, PerpetuumException(), OnBalanceUpdating(), if(), Perpetuum.Accounting, GetBalance(), OnCommited() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), ResetFinishedMissionsOnServer(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetSuccessfullyFinishedMissions(), GetFinishedAndLastMissions(), FinishedMissionsClearCache() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ToDictionary(), Perpetuum.Zones.PBS.EnergyWell, OnLoadFromDb(), PBSActiveObjectAction(), OnUpdateToDb(), OnInsertToDb(), GetDebugInfo() (+2 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.22
Nodes (9): Gate.cs, HasAccess(), using(), if(), UseGateWithCharacter(), OpenOrClose(), Gate(), DeleteAndCleanUp() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, if(), foreach(), Save(), Perpetuum.Zones.CombatLogs, SaveParticipantsToDb(), CombatLogSaver() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, switch(), Perpetuum.Zones.CombatLogs, if(), ToDictionary(), HandleCombatEvent(), CombatSummary() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), GetAll(), GetAllByAccount(), NotImplementedException(), Perpetuum.Accounting.Characters, Get() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), if(), CreateLoots(), foreach(), SpawnNpcs() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), if(), GetHistory(), Perpetuum.Players, NpcDeathLogEvent, WriteLogEventToDb() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), SpawnAllMembers(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers(), foreach() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Stop(), Start(), Perpetuum.Services.Relay, Update(), RefreshQueue(), foreach(), catch() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefreshNow(), AutoMarketViewModel(), LoadAsync(), OnIsRefreshingChanged(), catch() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, GetOrAddStandingHolder(), foreach(), SendStandingDataChangedToHosts(), StandingHandler(), OnStandingUpdated(), StandingsHolder(), SetStanding() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToAggressorAI(), Update(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), if() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), IsConfigMissionAvailable(), GetConfigMissionsByCategoryAndLevel(), IsCollectorAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), Perpetuum.Services.MissionEngine (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, using(), CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone, HandleRequest(), GetTeleport(), GetTeleportDescription(), VisitMobileStrongholdTeleport() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, BuildPacket(), OnMineralScanned(), if(), Perpetuum.Zones.Scanning.Scanners, Visit(), RandomizeDirection() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Stop(), Update(), Start(), Perpetuum.Services.MarketEngine, ConsolidateStatistics(), MarketAutoOrdersManager, ConsolidateStatisticsAsync() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, AuthOutcome, AuthenticateAsync(), catch(), Authenticator(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnShowPackagesChanged(), SeasonsViewModel(), OnIsInDetailChanged(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, BackToList(), if() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), NullProperty(), CalculateValue(), if(), OnPropertyChanged(), OnAfterPropertyChanging(), SetValue() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, DnsAddresses(), GatewayAddresses(), ipExtractor(), Open.Nat.Utils, UnicastAddresses(), IPAddressesProvider (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): LandMine.cs, LandMine, OnUnitsFound(), GetNoticedUnits(), IsInRangeOf3D(), AcceptVisitor(), UpdateUnitVisibility(), Perpetuum.Zones.LandMines (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), Prepare(), ProcessAreaHelper(), return(), if(), FillBufferWithCurrentAltitude(), DoTerraform() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionComponent(), ToDictionary(), ProductionLiveComponent, switch(), Perpetuum.Services.ProductionEngine, EffectiveAmount() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), GetTargetUnits(), ApplyEffect(), CheckDeploymentAndThrow(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Invariant(), if(), FROM(), ContentInvariantTests, foreach(), Every_documented_content_invariant_holds() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IntervalTimer(), if(), action(), Perpetuum.Timers, Reset(), Update() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), ReferenceEquals(), DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), CategoryFlagsPickerWindow(), InitializeComponent(), OnDoubleClick(), OnCancelClick(), if() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnPointsPerUnitChanged(), GetEffectiveRateLabel(), OnActivityTypeChanged(), if(), OnUnitScaleChanged(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, ReprocessSession(), AddMember(), Factory(), Perpetuum.Services.ProductionEngine, GetQueryDictionary(), foreach() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), Perpetuum.Services.EventServices, NpcChatEcho(), HandleMessage(), ChatEcho(), DirectMessenger() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel(), LoadAsync(), Perpetuum.AdminTool.ViewModels, if(), foreach(), QueueSave() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, LoggersModule, if(), ChannelLogger(), Load(), LoggerCache(), return() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ReferenceEquals(), ToString(), SetActivePresence(), SapAttackerPresence(), DeactivatePresence(), IsActivePresence() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, AddNode(), WriteLog(), GetNodesByArea(), if(), TryGetNode(), GenerateNewNode(), RunAction() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), using() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IsBanned(), GetBannedCharacters(), Ban(), IChannelBanRepository, UnBanAll(), UnBan() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), GetGangIDByMember(), IGangRepository, InsertMember(), Perpetuum.Groups.Gangs, DeleteMember() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, PrepareDeliverOneAssignment(), catch(), if(), AdministerDelivery(), foreach(), using(), TransportAssignment() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), if(), Perpetuum.Zones.PBS.CoreTransmitters, PBSCoreTransmitter(), PBSActiveObjectAction(), GetDebugInfo() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, foreach(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), RawSqlChange(), if(), BuildInsert() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, GetRelicLoots(), GenerateLoot(), HasValidLoots(), IRelicLoot, Perpetuum.Services.Relics, foreach() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Perpetuum.Services.EventServices, SetEvent(), Stop(), Update(), Start(), GetBonus(), EndEvent() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, Redeem(), RedeemableItemInfo(), RedeemDone(), if(), GoodiePackHandler(), foreach(), for() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, AcceptVisitor(), CheckAccuracy(), GetDamageBuilder(), Perpetuum.Modules.Weapons, UpdateProperty(), switch(), CalculateValue() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, Perpetuum.AdminTool.Common, LookupCache, foreach(), while(), RefreshTemplatesAsync(), RefreshEntitiesAsync() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), ToDictionary(), ICharacterSocial, GetFriendSocialState(), GetFriends(), Perpetuum.Services.Social (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, if(), CreateEffect(), GetProperties(), EccmModule(), Perpetuum.Modules.EffectModules, OnAction() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, if(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor(), CanUseAndCheckError() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, LockEventHandler(), Start(), switch(), Update(), Lock(), Cancel() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, WriteLog(), values(), if(), GetLogEventRecords(), GetAll(), CreateLogEventFromRecord() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, Perpetuum.Zones.Effects, GetEffectInfo(), EffectHelper(), GetEffectDefaultModifiers(), GetEffectDefaultModifiersDictionary(), foreach() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, BuildDelete(), BuildInsert(), foreach(), ComputeBulkChanges(), if(), Perpetuum.AdminTool.Editing (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), Equals(), GetHashCode(), NewToken(), EffectToken(), if() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Init(), Perpetuum.Items.Templates, RobotTemplateRelations(), Get(), foreach(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, CreateFromDbDataRecord(), Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), RareMaterialHandler(), RareMaterialInfo(), if() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), RawSqlChange(), foreach(), Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, ApplySnapshot(), if(), SeasonRow(), RefreshOriginalFromCurrent(), CreateNew() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), UpdatePlayerVisibility(), UpdateUnitVisibility(), SelectOptimalLockTargetFor(), Perpetuum.Zones.NpcSystem, OnUnitLockStateChanged(), OnUnitVisibilityUpdated() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, lock(), if(), AddTrade(), Perpetuum.Services.Trading, GetTrade() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, return(), ToDictionary(), ToScanResult(), MineralScanResultItem(), if(), Create() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, AcceptVisitor(), if(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), IsBeamPublic() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), SeasonsView(), OnLoaded(), if(), InitializeComponent(), Perpetuum.AdminTool.Views (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, CreateItemRequestHandler(), CreateItem(), GetTargetContainer(), HandleRequest(), if(), Perpetuum.RequestHandlers (+1 more)

### Community 623 - "Entity (Community 623)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, HandleRequest(), foreach(), catch(), using(), Perpetuum.RequestHandlers.Zone.PBS, if() (+1 more)

### Community 622 - "Entity (Community 622)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), ToDictionary(), Perpetuum.Zones.Intrusion, if(), IntrusionSiteInfo(), Get() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), foreach(), Perpetuum.AdminTool.NewItem, HasDuplicateFields(), Initialize(), LoadFromClone() (+1 more)

### Community 624 - "Entity (Community 624)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, RemoveSelectedStat(), OnRowChanged(), EntityDetailViewModel(), EnqueueDelete(), Discard() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, ContainerFinder(), foreach(), if(), ContainerMover (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), HandleRequest(), if(), Perpetuum.RequestHandlers.Markets, MarketAddCategory(), foreach() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), SetCreditChange(), TransactionLogEventBuilder, SetCreditBalance(), SetTransactionType(), Perpetuum.Common.Loggers.Transaction, Build() (+1 more)

### Community 621 - "Entity (Community 621)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ArtifactInfo(), GenerateArtifactInfo(), if(), NonPersistentArtifactInfo(), Perpetuum.Zones.Artifacts, DynamicArtifactInfo() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, Perpetuum, Create(), if(), foreach(), ToString(), PerpetuumException() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), HandleMessage(), NotImplementedException(), IEventProcessor, Perpetuum.Services.EventServices.EventProcessors, OnNext() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, if(), PBSStandingController(), IStandingController, AddStandingInfoToDictonary() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, switch(), foreach(), if(), Perpetuum.Bootstrapper.Modules, ArgumentOutOfRangeException(), Load() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), FromObject(), GetHashCode(), Perpetuum.GenXY, IsEmpty(), FromDictionary(), ToString() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRepairEnablerNode, PBSReprocessEnablerNode, PBSPrototyperEnablerNode, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), SaveBitmap(), if(), Bitmap(), CreateBitmap(), CreatePassableBitmap() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), Perpetuum.Services.ExtensionService, GetAllSparkExtensions(), GetRobotComponentExtensionBonus(), GetAllMajorExtensions(), GetAllCorporationExtensions(), foreach() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneDamage(), ModifyDroneArmorMax(), Initialize(), AcceptVisitor(), ModifyDroneRemoteRepairAmount(), Perpetuum.Items.Ammos, ModifyDroneMiningAmount() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), OnError(), if(), AcceptVisitor(), OnAction(), Perpetuum.Modules (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), UnBanAll(), UnBan(), GetBannedCharacters(), Perpetuum.Services.Channels, Ban() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), ToDictionary(), GetApplications(), foreach(), DeleteAll() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), WithError(), SetupMessageSender(), SetData(), MessageBuilder(), SetCommand(), if() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), catch(), Stop(), Perpetuum.Threading.Process, Update(), if() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, EntityDynamicProperties, Contains(), Clear(), Remove(), return(), ToGenxyString(), Set() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, LoadAllianceInfo(), SelectOpposingAlliance(), IsCorporationDefault(), GetAllianceEidByRace(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), if() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), ZonePBSFixOrphaned, if(), HandleRequest(), using(), foreach() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, CreateGarden(), ClearPlantsCircle(), ClearConcreteCircle(), action() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, return(), Perpetuum.Containers, GetOrThrow(), CreateWithRandomEID(), AcceptVisitor() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, Perpetuum.Accounting.Characters, CharacterWallet(), GetBalance(), OnBalanceUpdating(), OnCommited(), switch() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): Mission.cs, InitIssuer(), Mission(), LoadIssuer(), switch(), GetSlimInfo(), ArgumentOutOfRangeException(), GenerateMissionFromRecord() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Delete(), Update(), Perpetuum.Services.Channels, Insert(), GetAll(), ChannelRepository() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), foreach(), OnMineralScanned(), if(), Visit() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), Equals(), ClearAllConcrete(), HasFlags(), Perpetuum.Zones.Terrains, TerrainControlInfo (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, foreach(), CheckDeploymentAndThrow(), OnUpdate(), OnEnterZone(), GetTargetUnits(), SetDespawnTime() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, CoinQuantity(), foreach(), IsExistingIndex(), ToString(), Perpetuum.Services.MissionEngine.Missions, LoadIssuer(), CheckConsistency() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, Enter(), ActiveEnergyState(), EnergyStateFactory(), if(), PBSHighwayNode(), RefreshAll(), WarmUpEnergyState() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, foreach(), OnIsLoadingChanged(), catch(), CanRefresh(), EconomySinkEffectivenessViewModel(), RefreshAsync() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, if(), HunterPatrolAI(), Enter(), Update(), ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), ToDictionary(), ModuleInfo(), Perpetuum.Robots.Fitting, if(), CreateFrom() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, UpdateMovement(), if(), EnsureLock(), SupportAI(), RunSupportModules(), foreach(), BuildPath() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, MappingException(), if(), while(), NotSupportedException(), InternalCreatePortMapAsync(), CreatePortMapListen(), CreatePortMapAsync() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, DeleteRegisteredMembers(), foreach(), PBSRegGetEidsByRegisteredCharacter(), ClearMembersFromSql(), GetRegisteredMembers() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, if(), CalculateValue(), CpuProperty(), DecayChanceProperty(), AddProperty(), foreach(), SimulateFitting() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, HandleRequest(), CalculateBufferOffset(), foreach(), return(), ZoneSmooth, Perpetuum.RequestHandlers.Zone (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, PruneInactiveHostiles(), UpdateMovement(), while(), if(), WriteLog(), CoveringAI(), BuildPath() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), OnRemoved(), foreach(), EffectTargetSelector(), GetTargets(), AuraEffect, Perpetuum.Zones.Effects (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, ItemShopEntry(), Perpetuum.Services.ItemShop, IsInOperationRange(), foreach(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Buy() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, Perpetuum.AdminTool.Editing, RawSqlChange(), BuildInsert(), ComputeBulkChanges(), if(), foreach() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, LoadPlayerAndSendReply(), GetQueueInfoDictionary(), EnqueuePlayer(), IZoneEnterQueueService, SendReplyCommand(), Perpetuum.Zones (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Start(), Update(), Stop(), Perpetuum.Services.Relics, IRelicManager, GetRelicListDictionary() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, Check(), ItemEnablerExtensionChecker(), CheckExtensions(), if(), CheckItemEnablerExtensions() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), FormatConfigValue(), RawSqlChange(), foreach(), Perpetuum.AdminTool.NewItem, AppendEntityInsert() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Vector2(), TensionedEaseInEaseOut(), Perpetuum, DirectionTo(), DistanceFromLineSegment(), DistanceFalloff(), DirectionToVector() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), IsMatchingWithItem(), if(), GetResearchLevel(), GetResearchLevelByDefinition() (+1 more)

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, CreatePresenceConfigurationFromRecord(), if(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, GetAll(), Get()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), OnPresenceExpired(), Update(), LoadAll(), Factory(), GetPresences()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, if(), Update(), Start(), SelectRandomDirection(), Perpetuum.Zones.Movements, RandomMovement()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, SetValue(), Prepare(), Rollback(), GetValue(), Commit(), Perpetuum.Data

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), LogsToDictionary(), Perpetuum.Containers, in(), ContainerLogEntry, and(), ClearLog()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Perpetuum.Threading.Process, AddProcess(), Start(), while(), Stop(), UpdateLoop(), RemoveProcess()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, SetCurrentWeather(), GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), if(), FittingPresetApply(), foreach()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, ExtensionRevert, foreach(), if(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, IndustrialTargetSelectionStrategy(), GetStrategy(), TryInvokeStrategy(), TargetRichestTile(), TargetRandomTile(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), NpcSafeSpawnPointsRepository(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete(), Add()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Perpetuum.Modules.AdaptiveAlloy, while(), SetRenewRequired(), switch(), Unequip(), RegisterDamage(), SetupEffect()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, foreach(), using(), Perpetuum.RequestHandlers, if(), MineralScanResultDelete, HandleRequest()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Log(), IRoamingPresence, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnSpawned()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Perpetuum.Robots.EquipmentSets, EquipmentSetBonusCalculator(), Compute(), foreach(), EquipmentSetBonusResult()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, HandleRequest(), CreateCorporationHangarStorage(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, lock(), DequeueAccountInfo(), if(), while(), SendQueueInfoToWaitingClients(), SignInInfo(), LoginQueueService()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, IsRobotAllowed(), InitModules(), return(), EquipModule(), ChangeModule(), if(), foreach()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), if(), AddAutoMarketItemWindow(), InitializeComponent()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations, if()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostByED(), ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine, GetProductionCostModByED(), IProductionCostReader

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, if(), using(), PerpetuumException(), HandleRequest(), GangLeave()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Enqueue(), while(), TryDequeue(), PriorityQueue(), if(), Perpetuum.Collections

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), SubAmount(), Perpetuum.Common, CentralBank, AddAmount(), ICentralBank

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), if(), MissionHandler(), SignalParticipationAsync(), foreach(), EnqueueMissionEventInfoLocally()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), Perpetuum.RequestHandlers.Sparks, using(), if(), HandleRequest(), foreach()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Delete(), Insert(), Update(), IChannelRepository, Perpetuum.Services.Channels, GetAll()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockRow(), FlockSnapshot, Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), ZoneUnitReader(), CreateUnit(), catch(), GetAll()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, catch(), BuildMessageBody(), BuildHttpWebRequest(), GetXmlDocument(), MappingException(), Open.Nat.Upnp, foreach()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), BlurTerraformingOperation(), AcceptVisitor(), ProduceDirection(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), while(), Perpetuum, for(), action(), default(), IsNullOrEmpty()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), HandleRequest(), SparkTeleportSet(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Sparks

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Perpetuum.Tests.Regression, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), Issue033EmptyFlockTests(), Invoke()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), OnInsertToDb(), SetTargetDefinition(), ToString(), ToDictionary(), SetComponentsFromRunningTargets()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), Sender(), HandleRequest(), AddSafeSpawnPoint(), if()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Remove(), if(), Get(), CharacterExtensions(), Clear()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ExtensionBonus(), Equals(), ToDictionary(), Perpetuum.Services.ExtensionService, if(), GetHashCode()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), if(), catch(), DisplayException()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Perpetuum.Tests.Unit, ToBool_is_true_only_above_zero(), Min_returns_the_lower_of_the_two(), ValueTypeExtensionsTests, Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, GangKick(), using(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), HandleRequest()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), using(), GateSetName, HandleRequest()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetAdditiveComponent(), foreach(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), return(), GetFacilityInfo(), GetMaterialExtensionBonus()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, HandleRequest(), using(), ZonePutPlant, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), if(), Perpetuum.RequestHandlers.Markets, MarketInsertAverageForCF(), HandleRequest(), foreach()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), Start(), TimeKeeper(), SetStart(), Perpetuum.Timers, Reset()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, if(), using(), MineralScanResultMove, foreach(), HandleRequest()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Delete(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), IMineralNodeRepository, GetAll()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), LotteryItem(), WeightInfo(), Perpetuum.Items, AcceptVisitor(), if()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, RemoveSelected(), Perpetuum.AdminTool.ViewModels, Load(), TranslationsViewModel(), TryAddKey(), TryAddLanguage(), Save()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), return(), if(), DiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Reset(), ToString(), Update(), TimeTracker(), Extend(), Perpetuum.Timers

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, for(), Perpetuum.RequestHandlers.Zone, if(), ZonePlaceWall, using(), HandleRequest()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GangEffect, OnRemoved(), OnTick(), if(), Perpetuum.Zones.Effects, GetTargets()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, Start(), Update(), Stop(), AnonymousProcess(), Create()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, GetFriendSocialState(), GetFriends(), foreach(), RemoveFriend(), SetFriendSocialState(), ToDictionary(), Perpetuum.Services.Social

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Perpetuum.Services.Sessions, Start(), StaleOnlineFlagCensus(), Update(), Stop(), Report()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, HasRole(), ChannelMember(), ToString(), WithRole(), Perpetuum.Services.Channels, ToDictionary()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), Start(), WriteSessionCountToDb(), Update(), Perpetuum.Services.Sessions, SessionCountWriter()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), Perpetuum.Groups.Corporations, GetVolunteer(), TakeOverCeoRole(), ClearVolunteer(), AddVolunteer(), catch()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, if(), Factory(), DoTeleportAsync(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, DoTeleport()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Delete(), CreateVolunteerCEOFromRecord(), Update(), NotImplementedException(), Perpetuum.Groups.Corporations, Insert(), Get()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, MarketTaxChangeLogger(), LogEventFormatter(), Log(), Perpetuum.Services.MarketEngine, GetHistory(), Format()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), UnitProperty(), Perpetuum.Units, CalculateValue(), if(), foreach()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, if(), UnitVisibility(), ResetLineOfSight(), ExpiringLosHolder(), GetLineOfSight()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetActivePresence(), INpcPresences, Perpetuum.Zones.NpcSystem, GetNextPresence(), HasActivePresence(), GetAllActivePresences()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, SAPRelic, SetOutpost(), PopRelic(), if(), BuildAndAddToZone()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeBegin(), if(), CheckTradersAndThrowIfFailed()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), typeof(), foreach(), CommandsModule, GetCommands()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), DockAll(), catch(), foreach()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, HandleRequest(), GangSetLeader(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Gangs, using()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsZero(), IsInRange(), return(), Mix(), if(), Clamp(), IsApproximatelyEqual()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants, LoadPlantRulesWithOverrides(), PlantRuleLoader(), LoadRuleByName(), if()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, InitializeComponent(), NpcLootView(), Perpetuum.AdminTool.Views, OnReloadClick(), while(), OnSaveClick(), OnAddClick()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), Update(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, foreach(), if()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), GetRandomTargetPosition(), TeleportDescription, Perpetuum.Zones.Teleporting, IsValid(), ToDictionary()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootRow(), CreateNew(), ApplySnapshot()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, HandleRequest(), using(), ItemShopBuy, PerpetuumException(), Perpetuum.RequestHandlers, if()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), GangSetRole()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, Perpetuum.Players.ExtensionMethods, foreach(), SendEndProgressBar(), ToCharacters(), SendPacket(), SendStartProgressBar()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetCharacterDefaultExtensions(), GetExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService, IExtensionReader, GetEnablerExtensions()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), Perpetuum.AdminTool.Entities, if(), Entry(), Describe(), CategoryFlagsCatalog()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromCurrentTime(), GetDayState(), Perpetuum.Services.Daytime, if(), FromTime(), GameTimeInfo()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteInsurance(), DeleteAndInform(), return(), SendInsuranceListToCharacter(), InsuranceHelper(), IsInsured(), if()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), Perpetuum.AdminTool.Common, Convert(), if(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, MineDetectorModule(), SetupEffect(), AddProperty(), if()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), foreach(), Perpetuum.EntityFramework, DeleteTreeButNotRoot(), DeleteTree(), ForceUpdate()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Get(), foreach(), Perpetuum.Zones.NpcSystem.Flocks, Update(), PerpetuumException(), LoadAllConfig(), Insert()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, if(), NPCBaseGrowthState(), OnSpawned(), NPCBaseSpawnState(), for(), GrowSpawnState(), GrowthState()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, if(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, RepathToTarget(), Update(), HunterSelfDestructAI(), Enter()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, HunterDroneAI(), ToHunterPatrolAI(), ToHunterSelfDestructAI(), ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), if(), ReturnCorporationOwnderItems(), using()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), if(), GetByName(), AcceptVisitor(), Perpetuum.Containers.SystemContainers

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetAll(), foreach(), IMobileTeleportToZoneMap, MobileTeleportZoneMapCache(), GetDestinationZones(), Perpetuum.Zones.Teleporting

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, foreach(), ApplySetEffect(), Update(), Perpetuum.Robots.EquipmentSets, SetBonusEffectApplicator, if()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, foreach(), RedeemableItemRedeem(), if(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, if(), Start(), ListenerHelper(), AcceptSocketCallback(), catch()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository, Update(), GetAll(), Add(), Delete()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): Npc.cs, if(), EnqueueKill(), SearchForMissionOwnerAndSubmitKill(), Npc(), SetEP(), IsHostile(), IsWalkable()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), if(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu(), AddProperty()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, Equals(), BlockingInfo(), HasFlags(), SetFlags(), return(), Perpetuum.Zones.Terrains

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, SetValue(), SetArea(), GetArea(), ILayer, GetValue()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), Update(), Stop(), InterzonePresenceManager()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), PresenceSnapshot, ApplySnapshot(), CreateNew()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogEvent(), ChatLogFormatter, Perpetuum.Common.Loggers, LogMessage(), Format()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): Mapping.cs, switch(), ShoundRenew(), ToString(), GetHashCode(), Equals(), IsExpired(), Open.Nat

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, CheckArguments(), Command(), foreach(), ToString(), Perpetuum, if()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, catch(), TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), TargetPainterModule(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor(), AddProperty()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Update(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, Visit(), if(), ModuleActivator()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): Robot.cs, InitComponents(), StopAllModules(), if(), ResetTimer(), GetRobotComponent(), foreach(), CheckEnergySystemAndThrowIfFailed()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Find(), if(), Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder(), while(), FindPositionWithinIsland()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, if(), Close(), OnFinishOrNextClick(), InitializeComponent(), Perpetuum.AdminTool.Views, SeasonWizardWindow()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, HandleRequest(), GangDelete(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), using()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, OnAction(), Perpetuum.Modules, RemoteControlledDrillerModule(), AcceptVisitor(), if(), DoExtractMinerals()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Equals(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, if(), UnitLock(), ToString()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitTerrainLock(), VisitLock(), LockVisitor, ILockVisitor, Perpetuum.Zones.Locking

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), MissionSpot(), GetTerminalPositionsFromZone(), MissionSpotStat(), if(), GetRandomPointSpotsFromTargets()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), OnPeriodOver(), using(), catch(), AcceptVisitor(), CreateInteractionBeam()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, BuildScanArtifactResultPacket(), using(), foreach(), Visit(), Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, MissionLocation(), PerpetuumException(), UpdatePositionById(), Visit(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), if()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Disconnect(), Receive(), Send(), Perpetuum.Network, TcpConnectionEventHandler(), ITcpConnection

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Update(), IPseudoThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Perpetuum.Items.Templates, GetAll(), RobotTemplateReader, if(), CreateRobotTemplateFromRecord(), Get()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, CachedReadOnlyRepository(), NotImplementedException(), Get(), GetAll()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, DeleteRelatedExtensions(), Spark, ToDictionary(), SetRelatedExtensions(), foreach(), Perpetuum.Services.Sparks

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), Perpetuum.Tests.Fakes.Data, FromRows(), Empty(), ArgumentException(), foreach()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, if(), AddSetThresholdWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), if(), CorporationRentHangar(), HandleRequest()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, Log(), if(), PayReward(), PayQuantityAndReward(), PayAsMineral(), PayAsArtifact(), MissionTargetRewardCalculator()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), RefreshAsync(), foreach(), catch(), CanRefresh(), AutoMarketRawMaterialsViewModel()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), if(), TargetBlinderModule(), AddProperty()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), var(), Perpetuum.AdminTool.ViewModels, catch(), CanRefresh(), EconomyNicFlowViewModel(), RefreshAsync()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, MixValues(), HandleRequest(), ZoneDrawRamp, RampSample, PerpetuumException(), using()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, TechTreeService(), NodeUnlocked(), AddInfoToDictionary(), GetUnlockedNodes(), GetInfo()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, HandleRequest(), ActivityEvent(), if(), Perpetuum.RequestHandlers.Markets, MarketBuyItem(), using()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, SensorDampenerEventArgs, DamageTakenEventArgs, CombatEventArgs, KillingBlowEventArgs, DemobilizerEventArgs

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, for(), foreach(), ProcessStuff(), ProcessEnquedAreas(), PBSHighwayHandler(), if(), Init()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnModuleUse(), IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), AppendTopScoresToPacket()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), TakeDamage(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, foreach(), CalculateAbsorbedDamage(), CalculateKersValue()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, ResetDecayTimer(), OutpostDecay(), Perpetuum.Zones.Intrusion, DoDecay(), OnUpdate(), if()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, GetServerPosition(), ToDictionary(), DecorDescription, FindQuaternionRotationAndMirror(), FindQuaternionRotation(), GetHomogeneousPosition()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), OnUpdate(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithDuration(), WithPropertyModifier(), WithOwner(), if(), foreach(), EffectBuilder(), Build()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckContainerType(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, StackItems, CheckFieldTerminalRange()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Perpetuum.Containers.SystemContainers, MoveToTrash(), Trashcan, Get(), IsItemTrashed()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), SelectPrimaryTarget(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Exit(), AttackHostile(), Enter()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), OptimalRangeProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties, AddEffectModifier(), ApplyEffectModifiers()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, switch(), LoginViewModel(), OpenSettings(), Cancel(), LoginAsync()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), OnApplyEffect(), foreach(), CollectCoreConsumption(), GetTargetUnits()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddFlockRowWindow(), foreach(), InitializeComponent()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, RobotTemplateRelationsView(), while(), OnSaveClick(), OnAddClick(), InitializeComponent(), OnReloadClick()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), var(), Save(), ConnectionSettingsViewModel(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels

### Community 852 - "Entity (Community 852)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), Perpetuum.Timers, Update(), if(), _action(), CreateWithRandom()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), AddEnablerExtension(), Perpetuum.AdminTool.NewItem, AddResearchCost(), LoadFromClone(), Initialize(), AddTechTreeRow()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneDecorDelete, PerpetuumException(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, OnTargetScanned(), ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule, if(), foreach(), BuildScanResultPacket()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, if(), Stop(), SessionManager(), OnSessionAdded(), GetByAccount(), Add(), GetByCharacter()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, catch(), Perpetuum.Zones.Teleporting.Strategies, if(), Factory(), TeleportWithinZone(), DoTeleportAsync()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GetNextArtifactType(), HasArtifacts(), while(), foreach(), FindArtifactPosition(), GenerateArtifacts()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifactLoots()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, AcceptVisitor(), Perpetuum.Zones.Training, TrainingDockingBase(), return(), if(), GetTrainingCorporation()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, while(), SendReplyCommand(), ZoneEnterQueueService(), OnQueueChanged(), LoadPlayerAndSendReply(), if(), lock()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, GetAnyInfoDictionary(), FlushCache(), Get(), RemoveFromCache(), ToDictionary(), Perpetuum.Groups.Corporations, LoadCorporateInfo()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), AddLock(), AcceptVisitor(), OnEnterZone()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, AddProperty(), Perpetuum.Modules, SetupEffect(), if(), SupportRemoteControllerModule(), CreateAndConfigureRcu()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithFalloff(), WithOptimalRange(), WithSourcePosition(), WithExplosionRadius(), WithAttacker(), if(), WithDamage()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateFromRecord(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction(), if(), AcceptVisitor(), DoHarvesting()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnBalanceUpdating(), CorporationWallet(), GetBalance(), Perpetuum.Groups.Corporations, OnCommited(), SetBalance()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Perpetuum.Groups.Corporations.Loggers, SetMemberRole(), WriteLogEventToDb(), Factory(), CorporationLogger(), GetHistory()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, AcceptVisitor(), AddItem(), ReloadItems(), RelocateItem(), RobotInventory, SendUpdateToOwnerAsync(), Perpetuum.Robots

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, AddKeys(), DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets, Factory(), if(), EnqueueProgressInfo()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), if(), switch(), VisitTeleport(), VisitMobileTeleport(), TeleportUse(), ValidatePlayer()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), KioskSubmitItem

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), while(), StartMission(), StartAsync(), AdminMissionStartByRequest(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, InitializeComponent(), AddPresenceRowWindow(), foreach(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch(), GetUseResult()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree, using(), TechTreeDonate(), if()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreateIZGroupFromRecord(), GetAll(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), CreatePresenceConfigurationFromRecord()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), LootItem(), AppendToPacket(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, foreach(), AddSetThresholdViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), if(), MatchesFilter()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Create(), AcceptVisitor(), InfiniteBoxContainer, return(), Perpetuum.Containers, if()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, Perpetuum.Containers, PerpetuumException(), CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor(), GetMaximalQuantity()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator(), if(), while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, foreach(), GenerateNoise()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), Perpetuum.Modules, if(), EnergyDispersionEventArgs(), AddProperty(), EnergyDispersionModule()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CleanUp(), CharacterCleaner(), Perpetuum.Accounting.Characters, ProductionAbort(), MissionForceAbort(), if()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, GetAll(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), Get()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), if(), GenerateMineralNode()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, Perpetuum.AdminTool.Templates, ApplySnapshot(), CreateNew()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, if(), AddSetMemberWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), OnAddClick()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, foreach(), EntitiesModule, NamedParameter(), Perpetuum.Bootstrapper.Modules, InitItems(), Load()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToDictionary(), Update(), Perpetuum.Zones.NpcSystem.Flocks, ToString(), OnMemberDead(), GetRespawnTime(), GetNextSpawnTime()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), ProduceDirection(), SimpleTileTerraformingOperation(), if(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), OnCancelClick(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, if(), InitializeComponent()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), while(), SetLock(), if(), CombatDroneAI(), BuildPath()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), Undock, Perpetuum.RequestHandlers, PerpetuumException(), if()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), RemoveFromContainer(), if(), CreateTMCoin(), AddInfoToDictionary(), CreateASICoin(), Perpetuum.Services.ItemShop

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), SessionDiagnosticsTests, Perpetuum.Tests.Unit, A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), using(), Start(), Perpetuum.Accounting, catch(), foreach(), Stop()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, SetValue(), return(), OnAltitudeAreaUpdated(), if(), CalculateSlope(), OnAltitudeUpdated()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, if(), ToString(), PayOut(), Perpetuum.Services.Insurance, InsuranceDescription, InsurancePayOut()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, if(), CorporationVoteCast, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), RenewMappings(), RenewMapping(), CreatePortMapAsync(), catch(), foreach(), DeletePortMapAsync()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), while(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), return(), var(), ParsePartIds(), ExportAsync(), Perpetuum.AdminTool.Export, PartRef()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), if(), BitItem(), AttributeFlagsPickerViewModel(), ComposeValue()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), switch(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), CalculateValue(), if()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), PerpetuumException(), switch(), SetTargetPosition_ConfigTarget(), Log(), CheckTargetConsistency(), if()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), if(), Perpetuum, IsInRange(), for(), GetAngle()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, return(), IsAny(), IsAdminOrGm(), IsAnyPrivilegeSet()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, PlantPhase, ToDictionary(), while(), Perpetuum.Zones.Terrains.Materials.Plants, if(), GetNextState(), IsBlocking()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), SuggestName(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), LoadFromClone(), OnDefinitionNameChanged(), OnCategoryFlagsChanged()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), while(), Perpetuum.AdminTool.Packages, GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), MatchesAnyRoot()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, HandleRequest(), GetMissionLog(), RecordToMissionHistory(), MissionLogList, Perpetuum.RequestHandlers.Missions, if()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), PerpetuumException(), EndResearch(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), if()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Generate(), ISplittableLootGenerator, GetInfos(), Perpetuum.Services.Looting, ILootGenerator, GetGenerators()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, MtProductRepository, if(), CreateMtProductFromRecord(), GetAll(), Get()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, RefreshAsync(), Translate(), OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), Perpetuum.AdminTool.ViewModels

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectFactory(), ApplyTo(), EffectEventHandler(), AppendToStream(), Perpetuum.Zones.Effects, Update(), OnTick()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), switch(), Perpetuum.Bootstrapper.Modules, if(), NpcsModule, Load()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadAllAsync(), PresenceRepository(), PresenceLoad, while(), LoadZoneSpawnPicksAsync(), Perpetuum.AdminTool.Npc

### Community 833 - "Entity (Community 833)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Perpetuum.AdminTool.ViewModels, QueueSave(), Remove(), AddItem(), catch(), AutoMarketTradeListViewModel(), LoadAsync()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), if(), AddLanguageWindow(), OnAddClick(), InitializeComponent()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, if(), foreach(), AddAutoMarketItemViewModel(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), foreach(), FindUnsupportedKeywords(), if(), Perpetuum.Data

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, GetInvites(), IGangInviteService, Perpetuum.Groups.Gangs, RemoveInvite(), AddInvite()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), if(), SettingsLoader(), Perpetuum.Common, foreach()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToRetreatCombatDroneAI(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToAggressorAI(), UpdateHostile(), Update()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, GetTrade(), AddTrade(), ClearTrade(), Perpetuum.Services.Trading

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Heuristic(), Perpetuum.PathFinders, _calculator(), Calculate()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, using(), foreach(), MarketFlush(), HandleRequest()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views, AddKeyWindow(), OnCancelClick()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, OnGangDisbanded(), foreach(), GetInvites(), RemoveInvite(), Stop(), Perpetuum.Groups.Gangs

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), while(), if()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, using()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite(), HandleRequest(), if()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifacts(), GetArtifactLoots(), GetArtifactInfo(), IArtifactReader, Perpetuum.Zones.Artifacts.Repositories

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, ItemRepairer, Visit(), foreach(), Repair(), Perpetuum.Items

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): IState.cs, IState, Create(), _onUpdate(), _onEnter(), _onExit(), Perpetuum.StateMachines

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, using(), if(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, MoveLayerFile(), CreateLayerPath(), CreatePath(), ReadLayerAsByteArray(), Perpetuum.IO

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, if(), HasActivePresence(), ToString(), GetActivePresence(), GetAllActivePresences()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), PresenceFlocksWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), OnReloadClick(), Perpetuum.AdminTool.Views, if(), InitializeComponent()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, GetCalibrationDefaults(), if(), IsMatchingWithItem(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), CharacterCheckNick(), catch(), if(), Perpetuum.RequestHandlers.Characters

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSet()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), AttributeFlagsPickerWindow(), InitializeComponent(), OnCancelClick()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Perpetuum, Parse(), Message(), ToString()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete(), HandleRequest()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), if(), Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), OnAddClick(), InitializeComponent(), AddNpcLootRowWindow(), Perpetuum.AdminTool.Views

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), VisitLiquidLayer(), while()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnNameChanged(), Perpetuum.AdminTool.Packages, OnPropertyChanged(), OnItemCountChanged()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, using(), if()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), Perpetuum.Zones, while(), MiningLogEntry, Update(), Factory()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, Perpetuum.Host, OnStateChanged(), if(), catch(), HostStateService

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, LoadFlocks(), _flockConfigurationBuilderFactory(), DirectPresence(), for(), CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, DoHarvesting(), CreateBeam(), Perpetuum.Modules, LargeHarvesterModule(), if(), catch()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, ModifyValueByReactorRadiation(), AcceptVisitor(), AddProperty(), OnError(), OnAction(), Perpetuum.Modules

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, CalculateEp(), Perpetuum.Modules, GathererModule(), if(), OnGathererMaterial()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), catch(), NotifyListeners(), EventListenerService(), lock(), if()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), AddProperty(), SetupEffect(), OnApplyingEffect(), AcceptVisitor()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), CachedTechTreeService(), AddInfoToDictionary(), GetUnlockedNodes(), Perpetuum.Services.TechTree

### Community 902 - "Entity (Community 902)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Converter, Convert(), InsertToDb(), GetAllByCharacter(), Perpetuum.Groups.Corporations.Applications, DeleteFromDb()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, CopyToClipboard(), ExportScriptViewModel(), if(), SaveAs(), Perpetuum.AdminTool.Export

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), AccountConfirmEmail(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), AccountBan()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), ToDictionary(), Perpetuum.Zones.Teleporting, foreach(), if()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), foreach(), if(), Perpetuum.Groups.Gangs, RemoveInvitesByGang()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), if(), AcceptVisitor(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), Perpetuum.Zones.Effects, CoTEffect, if(), OnTick()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), return(), Perpetuum.EntityFramework, ToGenxyString(), Position()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, using()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Perpetuum, if(), Factory, TryCreate(), RegisterCreator()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostPrototyper, OutpostRepair, OutpostResearchLab, OutpostMill, Perpetuum.Services.ProductionEngine, OutpostRefinery

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, PerpetuumException(), BuildCommand(), if(), Log(), Perpetuum.Common.Loggers

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onError(), AnonymousObserver(), _onCompleted(), _onNext()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), OnPropertyChanged(), ValidateStep1(), if(), ScoringModeOption(), foreach()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, foreach(), DefaultZoneUnitReader(), if(), GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, MissionDeliver(), if(), HandleRequest(), using()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef, catch(), foreach()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, if(), CheckPlayersInRange(), UpdatePlayerScores(), PassiveHackingSAP(), foreach(), CheckInactivePlayers()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), NotImplementedException(), if(), GangRepository(), PerpetuumException(), InsertMember()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, Perpetuum.Services.Channels.ChatCommands, TryParseAdminCommand(), commandMethod(), IsAdmin(), IsAdminCommand(), CommandDelegate()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), ChannelManager(), LeaveChannel(), foreach(), if(), UpdateChannel()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitMobileTeleport(), VisitMobileWorldTeleport(), VisitTeleport()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, CoreBoosterModule(), Perpetuum.Modules, ConsumeAmmo(), OnAction(), if()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TakeTransportAssignment()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, ComputeAmountOnDeconstruct(), GetByTargetDefinition(), GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDead()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, OnSpawning(), if(), DoSpawning(), CheckReinforcements(), DoBeams(), ExpireWave()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), Generate(), foreach(), CompositeLootGenerator()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), PBSSetTerritoryVisibility, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), UpdateHighScore(), GetHighScores(), Perpetuum.Services.HighScores, HighScoreService, where()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Enter(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), ToAggressorAI(), FillModuleActivators()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Perpetuum.AdminTool.Settings, Load(), AppSettingsStore, if()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), LOSResult, LineOfSight(), GetAltitude(), CylinderIntersection(), Perpetuum.Zones

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): LandMine.cs, CheckDeploymentAndThrow(), OnDead(), IsDetected(), UpdateVisibility(), GetThis(), if()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, GetAll(), Insert()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet(), HandleRequest(), if(), Perpetuum.RequestHandlers, using()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), CorporationHangarSetAccess, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, LoadAsync(), foreach(), SeasonStatisticsViewModel(), Refresh()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, if(), using(), PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetRegisteredCharacters(), Perpetuum.Zones.PBS, GetMaxRegisteredCount(), ReloadRegistration()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), Visit(), if()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, BuildCommand(), if()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), ArmorRepairerBaseModule(), AcceptVisitor(), AddProperty(), Perpetuum.Modules, ArmorRepairModule()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendDrawFunctionFinished(), foreach(), PlaceOneType()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), MissionFlush(), using(), foreach(), Perpetuum.RequestHandlers.Missions

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, foreach(), EnergyStateFactory(), ActiveEnergyState(), PBSArmorRepairerNode(), WarmUpEnergyState(), if()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), catch(), MarketGetInfo

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), CombatPrimaryLockSelectionStrategySelector(), Create(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), Perpetuum.Robots.Fitting, GetAll(), CharacterFittingPresetRepository(), Get()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, Perpetuum.RequestHandlers.Production, foreach(), HandleRequest(), if(), ProductionInProgressCorporation()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), HandleRequest(), if(), CorporationSearch, Perpetuum.RequestHandlers.Corporations

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Init(), Perpetuum.Services.ProductionEngine, for(), ToDictionary(), Factory(), WriteToSql()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), Build(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, if(), ZoneRestoreOriginalGamma, HandleRequest(), Perpetuum.RequestHandlers.Zone, for()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, PopRelic(), incrementLifeSpan(), using(), SetLoots(), SetAlive(), if()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, HandleRequest(), switch(), Perpetuum.RequestHandlers, return(), GetMyKillReports

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, if(), HandleRequest(), CharacterDelete(), Perpetuum.RequestHandlers.Characters, using()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), PollAnswer, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, GetEnumDictionary(), DistanceConstants, foreach(), if(), Perpetuum.Zones

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetThresholds(), IEquipmentSetRepository, GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, if(), Perpetuum.Services.MarketEngine, Visit(), GetProfitingOwner(), ProfitingOwnerSelector

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, ToDictionary(), Perpetuum.Services.Relay, if(), for()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), HandleRequest(), Perpetuum.RequestHandlers, if(), switch()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), using(), switch(), TryGetRobotFromZone()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, CreateTerrainDataFilename(), for(), foreach(), LayerFileIO(), if(), while()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDockAdmin(), ForceDock, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), Start(), Update(), Perpetuum.Threading.Process, IProcess

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RebuildPickItems(), OnPropertyChanged(), foreach(), catch(), if(), RefreshFilter()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetDelete, HandleRequest()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), HandleRequest(), CharacterRename(), Perpetuum.RequestHandlers.Characters, if()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), HandleRequest(), using()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneDrawBlockingByDefinition(), foreach(), HandleRequest()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckFieldTerminalRange(), CheckActiveModules(), CheckContainerType(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), GetDefinitionConfigUnits(), return(), GetDefinitionConfigDict(), Perpetuum.RequestHandlers

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), KioskInfo, Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, if(), BeamBuilder(), WithTargetPosition(), WithDuration(), WithSourcePosition(), WithPosition()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), if(), CharacterGetProfiles()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationDocumentOpen

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, AddWithStack(), foreach(), AddMany(), if()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), GetItems(), Perpetuum.Services.Trading, Factory(), SetOffer(), TransferItems()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneCleanBlockingByDefinition(), HandleRequest(), foreach()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), IThreatManager, Remove(), Clear()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_reports_how_many_it_cleared(), Clearing_stale_flags_only_matches_rows_that_are_actually_set(), StaleOnlineFlagsTests(), Clearing_stale_flags_says_nothing_when_none_were_set(), Perpetuum.Tests.Unit

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, if(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation(), ProduceDirection(), AcceptVisitor()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCancelClick(), NewEntityWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), AccountOpenCreate(), HandleRequest()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnFirstLoaded(), AutoMarketView()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), Perpetuum.Modules.EffectModules, GetProperties(), ShieldHardenerModule(), UpdateAllProperties()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, Perpetuum.RequestHandlers.Corporations, using(), if(), CorporationDropRoles, HandleRequest()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), ModifyRespawnMultiplier(), CreateMemberInZone(), Log(), if(), RespawnAllDeadNpcs()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, StealthModule(), AddProperty()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, ForceRemove(), Perpetuum.Groups.Gangs, if(), GangInviteInfo(), Update()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, return(), Perpetuum.Zones, GetNameByZoneId(), Get()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, WriteSuccessLog(), Advance_SimpleTarget(), AdvanceTarget_WithQuantity(), PerpetuumException(), if(), MissionTargetInProgress()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, IntIDGenerator(), CreateLongIDGenerator(), CreateIntIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), PBSActiveObjectAction(), Perpetuum.Zones.PBS.Reactors, GetDebugInfo(), FeedWithItems(), CoreFromEnergyWell()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Perpetuum, Check(), if(), Argument()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, if(), Perpetuum.RequestHandlers.Channels, ChannelCreateForTerminals(), HandleRequest(), foreach()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, HasValue(), if(), OnPropertyChanged(), Perpetuum.AdminTool.Translations

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionInsuranceBuy()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, if(), ArmorHardenerModule, AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, GetNoticedUnits(), OnUnitsFound(), ProximityProbe

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), GetPlayerOrThrow(), ToPlayerOrGetOwnerPlayer(), GetPlayer(), SendMessageToPlayers(), Perpetuum.Zones

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterChanged(), if(), MatchesFilter(), CategoryFlagsPickerViewModel()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, values(), DeleteArtifact(), InsertArtifact()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, fixed(), if(), while(), Update()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Logger(), Exception(), Perpetuum.Log, Error()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), OnDamageTaken(), foreach(), OnTakeOver(), Perpetuum.Zones.Intrusion, IncrementNpcScore()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, using(), if(), MissionReset(), HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), PresenceFlocksViewModel(), foreach(), catch(), Perpetuum.AdminTool.ViewModels

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, if(), Kiosk(), AcceptVisitor(), GetKioskInfo()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, UnicastAddresses(), DnsAddresses(), Open.Nat.Utils, IIPAddressesProvider, GatewayAddresses()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), Perpetuum.RequestHandlers, if(), LoadAccount(), PerpetuumException()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnRemoved(), if(), InvulnerableEffect, OnTick(), Perpetuum.Zones.Effects

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), Perpetuum.ExportedTypes, return(), HasFlag(), EntityAttributeFlags()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Clear(), AddNewEntityName(), ChangeQueue, Add(), Perpetuum.AdminTool.Editing

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, ToCharacter(), GetCharacterIDs(), foreach(), if()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), Contains()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, AcceptVisitor(), OnError(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect(), OnApplyingEffect()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, AddPresence(), IPresenceManager, CreatePresence(), GetPresences()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnPresenceExpired(), if(), foreach(), OnSpawned()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, NpcReinforcementSpawner(), foreach(), CleanupAllAttackers(), if(), SpreadAggro(), UpdateAggro()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), AddProperty(), OnAction(), OnError(), AcceptVisitor()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, TryGetValue(), Perpetuum.Collections, ContainsKey(), Contains(), Clear(), CopyTo()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Factory(), GetDefaultPrice(), GetAverageWorldPriceByComponents(), GetAveragePrice(), LoadPrices(), Perpetuum.Items

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, PerpetuumException(), if(), HandleRequest(), ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDecorSet, if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, ExecuteTerraforming(), CalculateBufferOffset(), DisplaySlopesFromBuffer(), return(), if(), FillBufferWithCurrentAltitude()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), DefaultZoneUnitRepository(), Insert()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, IHighScoreService, GetHighScores(), UpdateHighScore(), GetCharacterHighScores()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary(), ITechTreeService

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), The_census_takes_a_reading_as_soon_as_it_starts(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), Two_flags_on_one_account_with_no_session_are_both_counted(), A_flag_whose_account_has_no_session_is_counted_as_orphaned()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, AccountGet(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, HandleRequest(), CorporationSetMembersNeutral(), foreach(), Perpetuum.RequestHandlers.Corporations, using()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, UpdateGlobalPurchaseCount(), if(), PerpetuumException(), ItemShop(), GetAll(), CheckStanding()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), HandleRequest(), CharacterWizardData(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationHangarPayRent, using()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), NpcBossInfoBuilder(), if(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), ArenaRelic, if(), Perpetuum.Services.Relics.Relics, PopRelic()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, SeasonDetailView(), while(), Perpetuum.AdminTool.Views, InitializeComponent(), OnBackClick()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, BuildStatusMessage(), if(), using(), OnFirst(), ExpiringPBSDockingBase(), SendMailStatusAsync()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), EnvironmentDiscoveryTests, Perpetuum.Tests.Integration.Infrastructure, Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnLoaded(), if(), EconomyInsuranceView()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Arm(), if(), IsArmed(), Perpetuum.Zones.Effects, Detonate()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), foreach(), HandleRequest(), ForceFactionStandings(), Perpetuum.RequestHandlers.Standings

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, HandleRequest(), AccountUnban(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, if(), using(), ExtensionBuyEpBoost()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), BaseGetMyItems(), if(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, HandleRequest(), ProductionLineStart(), using(), Perpetuum.RequestHandlers.Production, if()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), GetAccessLevel(), Get(), Perpetuum.Accounting, IAccountRepository

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), while(), Perpetuum.Zones, Factory(), EnqueueHarvestLog(), HarvestLogEntry

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), OnCreateClick(), InitializeComponent(), NewTemplateWindow(), Perpetuum.AdminTool.Views

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, FromRecord(), if(), InsertToDb()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), CreateSparksListMessage(), if(), CreateUnlockedSparkFromRecord(), UnlockSpark(), SparkHelper()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInviteReply(), using()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), HandleRequest(), SparkTeleportDelete(), if(), Perpetuum.RequestHandlers.Sparks

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Receive(), Open.Nat.Discovery, ISearcher, Search(), AnalyseReceivedResponse()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, AddTemplateRelationRowWindow(), OnAddClick(), OnCancelClick(), InitializeComponent()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToGuardCombatDroneAI()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, DatabaseFixture(), InvalidOperationException(), OpenConnection(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeCensus(), DescribeStaleLogin(), DescribeClosing(), Seconds(), Perpetuum.Services.Sessions

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo, PerpetuumException()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): Module.cs, if(), ApplyRobotPropertyModifiers(), AddProperty(), foreach(), OnUpdateProperty(), Module()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), GetAllByCharacter(), ISparkTeleportRepository, GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), await(), EconomyNicFlowView(), InitializeComponent()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), if(), using(), SocialDeleteFriend, Perpetuum.RequestHandlers.Socials

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, Perpetuum.Tests.Integration.Data, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, DockingBaseHelper(), CreateUnit(), if(), UnitHelper(), return(), GetAllPublicDockingBases()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), DeactivatePresence(), INpcPresence, IsActivePresence(), Perpetuum.Zones.NpcSystem

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, Create(), AnonymousDisposable(), if(), Dispose()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), Perpetuum.Services.MarketEngine, IsVisible(), CreateCollector(), GetBaseEid(), GetAveragePriceByMarket()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), FindMyStructure(), for(), if(), foreach(), switch()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), CleanEnvironmentWithMirrorAndTurns(), if(), foreach(), using()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, Perpetuum.Modules.Weapons, FirearmWeaponModule(), GetDamageBuilder(), AddProperty(), CheckAccuracy()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), Build()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, foreach(), Pack(), PerpetuumException(), Perpetuum.Items, ItemPacker, if()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Prepare(), Perpetuum.Data, _onCommit(), Commit(), InDoubt()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, using()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), AcceptVisitor(), DoTerraform(), Prepare(), Perpetuum.Zones.Terrains.Terraforming

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), if(), foreach(), DeleteAllRegistered(), CorporationDocument(), CorporationDocumentConfig()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, foreach(), Execute(), ExecuteHelper(), DbQuery(), SetParameter(), if()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools, AccountDelete(), HandleRequest()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), NpcAddSafeSpawnPoint, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), action(), for(), using(), Perpetuum

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, while(), PopulateModulePicks(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels, CategoryFlagsMask(), OnModuleDefinitionChanged()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterRetreatAI(), ToHunterPatrolAI(), ToHunterSelfDestructAI(), Update()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Identifier(), OfNullableInt(), Of(), Perpetuum.AdminTool.Editing

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, foreach(), if(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), RandomFlockSelector()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), TerrainLock()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), GetInsurancePrice(), foreach(), return(), InsuraceFacility(), InsuranceBuy()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, Perpetuum.Modules, HunterRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty(), SetupEffect()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Perpetuum.Items, Activate(), if(), PerpetuumException(), RespecToken

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), FlockConfigurationRepository(), GetAll(), cast(), Delete(), GetAllByPresence()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), SetHomeRange(), FromDictionary(), Factory(), action(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, foreach(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, CompositeArtifactGenerator(), AddGenerator()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), ServerWideEpBooster, Perpetuum.Items, Initialize(), Activate()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitRepository, Insert()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), ZoneDrawAllDecors, foreach(), catch(), Perpetuum.RequestHandlers.Zone

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, GetFinishedAndLastMissions(), SelectAndStartConfigMission(), PerpetuumException(), TriggeredMissionStart(), SelectAndStartRandomMission(), if()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, if(), RemoveAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, LoadAsync(), catch(), OnPropertyChanged(), ShowPackagesPanel(), NavigateToSeason(), NewSeason()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Add(), Update(), Perpetuum.Timers, TimerList

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetSourceZone(), SetTargetTeleport(), SetTargetZone(), SetType(), TeleportDescriptionBuilder()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), HandleRequest(), using(), ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnConfirmClick(), InitializeComponent(), ConfirmSqlWindow(), OnCancelClick()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), ArtifactLootItems(), if(), TrainingArtifactLootGenerator()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), PerpetuumException(), HandleRequest(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), ConvertBack(), EnumIntConverter, Perpetuum.AdminTool.Common, Convert()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), Perpetuum.RequestHandlers.Production, using(), ProductionRemoveFacility(), HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), if(), MissionStart(), Perpetuum.RequestHandlers.Missions, using()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), HandleRequest(), SendSafeSpawnPoints()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), NpcSetSafeSpawnPoint, HandleRequest()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), SendAllPresetsToCharacter(), using(), FittingPresetSave(), Perpetuum.RequestHandlers.FittingPreset

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), Perpetuum.Zones.Environments, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), IEnvironmentHandler

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Update(), if(), AwardPseudoThreats(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, OnSubscribe(), Update(), GetCurrentDayTime(), Perpetuum.Services.Daytime, Subscribe(), if()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, PerpetuumException(), HandleRequest(), if(), ZoneItemShopList, Perpetuum.RequestHandlers.Zone

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), if(), HandleRequest()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectHandler

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Perpetuum, Min(), DivideTicks(), Divide(), Average(), Max()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent(), if()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, if()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, TechTreeInfoService, GetGroupInfos(), GetPrices(), GetNodes(), Perpetuum.Services.TechTree

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), PerpetuumException()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, if(), RemoveResearchCost(), HasDuplicatePointTypes(), RemoveTechTreeRow(), RemoveEnablerExtension(), foreach()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), GetWorldTargets(), if(), Perpetuum.Zones.Teleporting, foreach()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, Exception(), catch(), UpnpSearcher(), Discover(), if(), foreach()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), foreach(), NeuralyzerModule(), if(), Perpetuum.Modules

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, ClearPlantBlocking(), for(), IsPassable(), DamageToPlantOnArea(), IsBlocked(), if()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetNpcLootInfos(), GetIntrusionLootInfos(), GetFlockLootInfos(), ILootService, Perpetuum.Services.Looting

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, ToString(), IsBetween(), GetHashCode(), FromDelta(), Perpetuum, return()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), OnSelectedEquipmentSetChanged(), InitializeMaterialLists(), OnActivityTypeChanged(), OnSelectedPackageChanged()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers(), SapAttackersRepository, CreateFromRecord(), CreateSapAttackersSpawn()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, lock(), TradeRetractOffer(), HandleRequest()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), AggressiveBehavior(), Create()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Threat(), ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), Perpetuum.Robots.Fitting, CorporationFittingPresetRepository()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, Ping

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), EnergyStateFactory(), WarmUpenergyState(), PBSFacilityUpgradeNode(), ActiveEnergyState()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), CorporationRename(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), Perpetuum.Timers, if(), GlobalTimer()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Perpetuum.Zones.NpcSystem, OnSummonSuccess(), Initialize()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Perpetuum.StateMachines, ChangeState(), FiniteStateMachine, Update()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), CreateFromRecord(), if(), PerpetuumException(), SparkTeleportRepository()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, foreach(), ZoneExtensions, FindContainerOrThrow(), FindContainer()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), Perpetuum.Converters, _converter(), Convert()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, Perpetuum.RequestHandlers.Production, ProductionHistory, if(), HandleRequest()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Perpetuum.Items, Activate(), CalibrationCapsuleRecord()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CreateDeployableItem(), Perpetuum.Deployers, CanDeploy(), PerpetuumException(), if()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, switch(), PerpetuumException(), if(), GenxyException(), CanUse()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), Perpetuum.Deployers, CanDeploy(), AreaBombDeployer()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), CustomRiftConfig(), CustomRiftConfigReader(), GetById(), if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, ZoneKillNPlants, if(), HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), Perpetuum, IsNullOrEmpty(), foreach()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, InverseBoolConverter, Convert(), ConvertBack()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, Init(), GetByPresence()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RobotTemplatesModule, CachedRobotTemplateReader()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, MineralScanResultCreateItem

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionAbort(), using()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentCancel, HandleRequest()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, LimitedBoxContainer, Perpetuum.Containers, if(), AcceptVisitor()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Insert(), Update(), Perpetuum.Tests.Fakes.Sessions, FakeAccountRepository(), GetBySteamId()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), OnFilterTextChanged(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach(), CharacterList()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, ICharacterExtensions, Get(), Remove()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, Load(), if(), Perpetuum.Bootstrapper.Modules

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), ValidateMessage(), TryGetValidPosition()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, using()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), GetHashCode(), PBSConnection(), WriteLog(), AddWeight()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToString(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, Perpetuum.RequestHandlers.Mails, using(), HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), Perpetuum.Network, catch(), fixed()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), ApplyMiningAmountModifier(), CalculateValue(), Perpetuum.Modules, TryGetMiningAmmoModifier()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, foreach(), GenerateTerritoryDictionary(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetRandomPosition(), Point(), Perpetuum, Ground(), GetCenter()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), using(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), PBSSetReinforceOffset, using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), ProductionRefine(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Perpetuum.Log.Formatters, Format(), _formater()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionFreeLockedEp()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), InterzoneRoamingPresence(), if(), InterzonePresence(), OnFlockRemoved()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit(), SetCredit()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Perpetuum.Players, Packet(), Build()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), BuildConnectionString(), ConnectionSettings, Perpetuum.AdminTool.Settings

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, ForceConfirmEmail(), ToDictionary(), Account

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), LazyLookup(), Perpetuum.Collections, GetEnumerator()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), ToAggressorAI(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, AdminCommandData, Create(), CommandArgs(), Perpetuum.Services.Channels.ChatCommands

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, LoadExtensionCategories(), ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, foreach()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleDecorEnvironment

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), Perpetuum.AdminTool.Economy, var(), while()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, Build(), Generate(), while(), IsPassable()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Init(), OnConnectionCreated(), AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnSave()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, Init(), DefaultPropertyModifierReader, GetByDefinition()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, if(), return(), for(), GetNames(), ToEnumerable()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Start(), NullMovement, Update()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, HandleRequest(), CharacterIsOnline(), Perpetuum.RequestHandlers.Characters, if()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), MissionArtifactGenerator()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), CompositeArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), IAltitudeLayer, GetValue(), GetAltitude(), Perpetuum.Zones.Terrains

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnUpdated(), OnAreaUpdated(), for(), Layer()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), foreach(), Perpetuum, DateTimeOffset(), Clear()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), Perpetuum.Services.EventServices.EventProcessors, TryGetWeatherMessage(), HandleMessage(), TryGetGameTimeMessage()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, if(), GetBeamDelay(), GetBeamByDefinition()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), HandleRequest(), Perpetuum.Host.Requests, IRequestHandler

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), if()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, IZoneManager, GetPlayer(), TryGetPlayer(), ZoneManager, Perpetuum.Zones

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest(), CorporationHangarListAll()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Build(), UnitPropertiesUpdatePacketBuilder(), foreach(), Perpetuum.Units

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, Perpetuum.Services.Sparks, GetAllBySparkID(), foreach(), SparkExtensionsReader

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, if(), SetDecor(), return(), catch(), DecorHandler()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, CheckResult(), GetRandomPos(), FindClosestWalkable(), Find()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects, catch()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, GetRifts

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller(), GetMessage()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), ToDictionary(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionTarget()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), if(), PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, RemoteControlledUnit, AddProperty(), Initialize()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, if(), CharacterSetNote, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), foreach(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), int(), ToString(), if(), Perpetuum.Services.Sessions

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), Perpetuum.Services.Social, FriendInfo(), ToDictionary()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationSetColor

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, CheckBlockingAndThrow(), Deploy(), GateDeployer()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), Perpetuum.RequestHandlers.Channels, using(), HandleRequest()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), SignOut, using(), Perpetuum.RequestHandlers

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, using(), SetRobotTint, HandleRequest()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, ChangeModule(), HandleRequest(), using()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), if(), Perpetuum.Zones.Terrains

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if(), ArtifactScannerAmmo()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), HandleRequest()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceStanding()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), PvpRiftSpawnPositionFinder(), RiftManager(), FindSpawnPosition(), SpawnRift()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), ItemCountOnZone()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnStateChanged(), OnAction(), CanApplyEffect(), AcceptVisitor()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, GiftOpen(), using(), HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), Perpetuum, catch(), if()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, TrainingReward(), GetAllRewards(), TrainingRewardRepository()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, if(), CollectReprocessSession(), ReprocessQuery(), Reprocessor(), RealMaxSlotsPerCharacter()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRepair(), using()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, if(), HandleRequest()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, HandleRequest(), Perpetuum.RequestHandlers, GetNews, if()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), ToString(), DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), ApplyFieldEffect(), if(), FieldEccmEffectGenerator(), AddProperty()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteStart

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineDelete(), using()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteDelete

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete(), HandleRequest(), if()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): Channel.cs, Channel(), if(), SendToAll(), GetMember(), SendToOne()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), IArtifactRepository, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), Start(), GangInviteService(), Update(), AddInvite()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations, using()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), Perpetuum.RequestHandlers.Standings, StandingList(), HandleRequest()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), for(), GenxyWriter(), WriteChar(), WriteHexInteger()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), Dock

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest(), MissionSpotPlace

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateList(), HandleRequest()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), IndustrialTurret(), if(), Kill(), IsHostile()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, Container, GetContainersWithItems(), GetOrThrow()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, PerpetuumException(), LoadItemOrThrow(), if(), LoadItem()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), Perpetuum.RequestHandlers.Missions, MissionResolveTest(), HandleRequest()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, RecordActivity(), Perpetuum.Services.Seasons, OnCharacterLogin()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), UpdateSlope(), SlopeLayer(), for(), CheckSlope()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), Perpetuum.Services.Social, SocialService, GetCharacterSocial()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions, using()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), foreach(), if(), AddPresence(), CreatePresence()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), if(), ItemPropertyModifier(), Modify(), Create()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), Init(), EPBonusEventService(), if(), Dispose()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), CorporationPayOut, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), IUpdateableLayer, CopyAreaToByteArray()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, using(), ProductionSpawnCPRG, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, FlockLoad, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), LoadAllAsync()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherEventListener(), Perpetuum.Services.Weather, _onNext(), WeatherMonitor()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), OnOrderTypeFilterChanged(), CanRefresh(), if(), foreach()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, Builder(), TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, ITechTreeInfoService, GetNodes(), GetGroupInfos()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), Perpetuum.Units.DockingBases, UndockSpawnPositionSelector, SelectSpawnPosition()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), RobotSetup(), Perpetuum.Robots

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, Perpetuum.AdminTool.Common, Convert(), ConvertBack()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), PBSEnergyWell(), foreach(), if(), SaveToDb()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), ToActiveAI(), TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), HandleRequest(), using()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), for(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies, DoTeleport()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, SelectActiveRobot()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), Perpetuum.Modules, AcceptVisitor(), OnAction(), AddProperty()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), foreach(), IntrusionEnabler()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, HandleRequest(), using()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), switch(), Perpetuum.Log.Loggers, Log()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), OnValidate(), OnBuild(), Perpetuum.Items.Templates, CreateFromDictionary()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, GangModule(), AddProperty(), SetupEffect()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, GoodiePackRedeem(), using(), HandleRequest()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), JumpAnywhere(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), AddProperty(), ApplyFieldEffect(), GetTargetsByPosition(), if()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), SetComponents(), foreach(), if(), RandomCalibrationProgram()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), Perpetuum.Tests.Infrastructure, lock(), if()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteSetTopic

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), ToString(), return(), Perpetuum, GetHashCode()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), TransferData(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), foreach(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, ProductionCancel(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSubmit(), if()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterSearch

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), OnCloseClick(), Perpetuum.AdminTool.Views, ExportScriptWindow()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, HandleRequest()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, using(), MassMailOpen, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Shutdown(), Perpetuum.AdminTool

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, Update(), RunTask(), FindNextRoamingPosition()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Start(), Stop(), if(), Perpetuum.Threading.Process

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Build(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Log(), Perpetuum.Tests.Fakes, Clear()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), HandleRequest(), BaseGetInfo(), Perpetuum.RequestHandlers

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem, for(), IN(), LoadAsync()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, if(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), ZoneMakeGotoXY(), foreach(), Perpetuum.RequestHandlers.Zone

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), ServerInfoService(), Perpetuum.Services.Relay, if()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, Init(), if(), catch(), using(), RecalculatePricesAndRenewOrders()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), if()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), InactiveAI(), ToInactiveAI()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), OnPeriodOver(), if(), RegisteredPlayer(), foreach()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), UpdateNews

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), Dispose(), PlayerMoveCheckQueue(), if(), catch()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, CorporationCreate(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions(), GetFinishedAndLastMissions()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterPatrolAI(), Enter()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToString(), randomQuantity(), ToDictionary(), GetHashCode(), Perpetuum.Items

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, Init(), CachedRobotTemplateReader()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, MarketStateRequestHandler(), GetMarketState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), LazyInitCycleTime(), PBSActiveObjectAction(), Perpetuum.Zones.PBS, OnUpdate()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), SetID(), With(), FlockConfigurationBuilder(), Build()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetVisibleUnits(), UpdateVisibility(), GetThis(), CreateInfoDictionaryForProximityProbe(), if()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest(), using()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), NullLootGenerator, GetInfos(), Perpetuum.Services.Looting

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), HandleRequest(), RemoveMissionStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Node(), Perpetuum.Zones.NpcSystem.AI, GetHashCode()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, lock(), OnRequipUnit(), if(), ProcessDamage(), DamageProcessor()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if(), AccountCreate()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, SetCredit(), GetCredit(), Perpetuum.Accounting.Characters

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToString(), ToDictionary(), ExtensionInfo()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), LayerVisitor

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), Perpetuum.Reactive, Observer, OnError(), Subscribe()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsNotNull(), IsInRange(), ArgumentNullException(), IsTrue(), Open.Nat.Utils

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, NpcLootRepository(), LoadAllAsync(), while()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, MailOpen, HandleRequest(), using()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), PollGet, Perpetuum.RequestHandlers, if()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), HandleRequest(), ExtensionHistory()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), GetNodes(), Perpetuum.Services.TechTree, CachedTechTreeInfoService()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, if(), CharacterTransactionLogger, BuildCommand()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketInsertStats

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, HandleRequest()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, MaterialInfo, ItemInfo(), ToItem(), Perpetuum.Zones.Terrains.Materials

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, MaterialHelper(), LoadMaterials(), GetMaterialInfo()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerUpdated(), LayerAreaUpdated()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, HandleRequest(), RobotEmpty, using()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), ZoneFillGroundTypeRandom, PickRandom(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneItemShopBuy

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Delete(), Update(), Perpetuum.Robots.Fitting, Insert(), if()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), LoadAggregateInfos(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), if(), Perpetuum.Zones.Training, TrainingKillSwitch

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), BaseSelect

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), new(), if(), AutoMarketRepository(), while()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, CheckConsistency(), PlantRule(), ToString(), GetBlockingHeight(), return()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, Get(), GetAll(), IPresenceConfigurationReader

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine, Init(), ProductionComponent()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, catch(), StackTo

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStanding(), GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStopFacility(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities, catch(), using()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, Perpetuum.Modules.Terraforming, using(), OnAction(), ConsumeAmmo(), CreateBeam()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), GrowingNPCBasePresence(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, PBSFeedableInfo, if(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminListAll()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), return(), if(), foreach(), HasAccess()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, HandleRequest(), Perpetuum.RequestHandlers, RequestInfiniteBox, using()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneClearWalls

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), Perpetuum.RequestHandlers.Zone, Visit(), if()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Exception_is_recorded_as_an_exception_event(), Perpetuum.Tests.Unit, Info_is_recorded()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Perpetuum.Items, Unpack(), Visit()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), TryInvokeCommand(), ParseAdminCommand(), if(), AdminCommandRouter()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), HandleRequest(), ChannelLeave(), Perpetuum.RequestHandlers.Channels

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), IRoamingPathFinder, FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, LoadFromGenxy(), RebuildSlots(), if(), PopulatePicks(), foreach()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), ITaggable, Perpetuum.Units, GetTagger()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), GetLootItemBuilder(), if(), RelicLootItems(), RelicLootGenerator()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), while(), foreach(), Perpetuum.Collections.Spatial, for()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), IsDefinitionDynamic(), GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetList

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Perpetuum.Log.Loggers, _logger(), Log()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), HandleRequest(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), MailMoveToFolder, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), HandleRequest(), ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus, using(), HandleRequest()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, toDictionary(), TrackedMail, if()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), Create(), IContainerAccessChecker, Perpetuum.Containers, CheckDockedState()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MailDelete

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), EffectPacketBuilder(), Perpetuum.Zones.Effects, if()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), Perpetuum.Modules.EffectModules, AddProperty(), SetupEffect()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), ExtensionReader(), GetAllRaceExtensions(), if(), GetEnablerExtensions()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), Update(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts, return()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, EntityFactory(), Create(), Perpetuum.EntityFramework, if()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), BuildScanResultPacket(), ItemScannerModule(), HandleOffensivePVPCheck()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), Update(), DoGiveExtensionPointsToAccounts(), Perpetuum.Services.ExtensionService, GiveExtensionPointsService

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), Activate()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, Log(), foreach(), CompositeLogger()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, foreach(), if(), DrillerModule(), CheckEnablerEffect(), DoExtractMinerals()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), PriceCalculator(), ItemPriceHelper(), Visit(), if()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemList(), using()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, MissionStartFromZone(), using()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), CorporationDeleteApplication, Perpetuum.RequestHandlers.Corporations, if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), RedeemableItemActivate(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, foreach(), IsRelated(), CalculateValue(), AddEffectModifier()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), Perpetuum.Zones.Artifacts, ArtifactLoot(), IArtifactLoot

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer, HandleRequest(), using()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Create(), Perpetuum.Items.Templates, Validate(), Build(), ToDictionary()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): Zone.cs, foreach(), UpdateUnits(), UpdateSessions(), if(), MeasureUpdate()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, if(), foreach(), catch(), StopProcess(), ProcessManager()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Factory(), GetOrAddCorporation(), Perpetuum.Groups.Corporations, HandleCorporationCommand(), switch()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationHangarLogClear

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, GenerateDeliveryHelpers(), DeliverSingleMission(), DeliverMissionByRequest(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Health_ClampedToByteRange(), PlantRuleTests, Perpetuum.Tests.Unit, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToDictionary(), ToString()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), AppendTopScoresToPacket(), GetWinnerCorporationEid(), OnDead(), if()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), using(), MailDeleteFolder, Perpetuum.RequestHandlers.Mails

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, DoRefresh(), Perpetuum.Services, Update()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), for(), ProcessCircleHardEdge(), UpdateControlInfoWithinRange(), if()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), PBSObjectSaver(), Perpetuum.Zones.PBS, if()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, if(), SoapClient(), using(), InvokeAsync(), GetWebResponse()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, using(), HandleRequest(), ProductionGetCPRGFromLine(), Perpetuum.RequestHandlers.Production

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), ProductionResearch(), Perpetuum.RequestHandlers.Production, using()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, switch(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), ApplyEffectModifiers(), CalculateValue()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Perpetuum.Builders, Build(), builder()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSetParameter, if()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, AutoMarketStatisticsViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh(), Translate()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication, HandleRequest(), if()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), AddLogEntry(), if(), WriteLog(), ContainerLogger()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), IsInAssignment(), GetLootItems(), foreach(), if()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentDelete

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, OnPropertyChanged(), if(), foreach(), catch(), TryAdd()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, ToDictionary(), CheckGlobalLimit(), CreateTargetItem(), RemoveFromContainer()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), Perpetuum.Data, ToEnumerable(), while()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), DefaultSystemContainer, Create(), Perpetuum.Containers.SystemContainers

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Factory(), Perpetuum.Zones.Scanning.Scanners, Scanner()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Perpetuum.Wallets, GetBalance(), OnCommited(), Wallet(), ToString()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, ProductionUnrepairItem, HandleRequest(), using()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Perpetuum.Zones.Beams, Clear(), Add()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), if(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), foreach(), ValidateMissionObjectLocations()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, switch(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), Build(), WreckBeamBuilder(), Perpetuum.Units

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), Perpetuum.Items, LootInfo(), Gift()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Artifact(), ToString(), Perpetuum.Zones.Artifacts, ToDictionary()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, RequestStarterRobot, using(), HandleRequest()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), if(), return(), WallHealerDeployer(), DecreaseMedicineAmount()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts(), Artifact()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionRandomPoints()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), HandleRequest(), using()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, CalculateGridSize(), Size(), Perpetuum.Collections.Spatial

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), GetEpForNpc(), Perpetuum.Zones.NpcSystem

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), SetStatus(), if(), catch()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), Get(), Perpetuum.Services.Sessions, ISessionManager

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), foreach(), OnGathererMaterial()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, if(), GetObjectData(), ArgumentNullException()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, Create(), Build(), foreach()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), if(), OnValidate(), OnBuild()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), Perpetuum.Items.Templates, OnBuild(), OnValidate()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), ICombatLogSaver, Perpetuum.Zones.CombatLogs

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, Perpetuum.Robots.Fitting, DeleteById()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, RechargeCore(), ICoreRecharger

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), if(), Perpetuum.Modules

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), Perpetuum.Services.MissionEngine, TestOne(), catch()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, TeleportList(), HandleRequest()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Combine(), Perpetuum.Items.Extensions, PropertyModifierCollection()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), Perpetuum.Zones.Intrusion, SAPInfo()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Perpetuum.Network, Post()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), GetName(), Perpetuum.Zones.Terrains.Materials

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, foreach(), SendPackets()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, Log(), ILogger

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Build(), Perpetuum.Robots, GetOrThrow()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), if(), GetWithItems(), GetFromStructure()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), if(), LookUpContainerForMissionDeliverItems(), foreach()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, Perpetuum.Services.EventServices.EventMessages, EventMessageSimple(), GetMessage()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Log(), Perpetuum.Log.Loggers, Dispose(), BufferedLogger()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, ConsoleLogger()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), IntIDGenerator(), Perpetuum.IDGenerators

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock(), VisitLock()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), TryAdd(), catch(), OnPropertyChanged()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayClose()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, RelayOpen(), HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), WriteLog(), ToInactiveAI(), AttackHostile()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), UpdateVisibility(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), if(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SiegeItem(), SendProgressToPlayer(), SpecimenProcessingSAP()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailList

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackList()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), BaseGetOwnershipInfo

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), SocialGetMyList, Perpetuum.RequestHandlers.Socials

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, HandleRequest(), CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), CreateRobotFittingPresetFromRecord(), GetAll(), Get()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), foreach(), GetZone(), ContainsZone()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneSelfDestruct()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), CombatDrone(), if(), IsCommandBotPrimaryLock()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), Perpetuum.Accounting.Characters, CharacterProfile

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, if(), GetModifiers(), Init()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDown()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), for(), CollectEnvironmentFromPosition(), if()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), Update(), if()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), GetAllByCorporation(), ConvertTo(), ToDictionary()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), OnCompleted(), OnDispose(), Create()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), while(), Perpetuum.AdminTool.Entities, BuildRoots()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, ToDictionary(), Perpetuum.Zones.PunchBags

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, AllianceRoleHistory, HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), Perpetuum.Network, for(), OnProcessReceivedRawData()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), if(), EffectModule(), SetupEffect()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownState()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ServerInfoGet()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoSelectNpcsFromPool(), CreateAndAddFlock(), DoStrictDefinitionFlocks()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), CleanExpiredThreats(), PseudoThreatManager(), lock()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, ToDictionary(), HighScore()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmo(), MiningCycleTimeModifierProperty(), if(), MiningAmmoModifier()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, InfoProperty(), CalculateValue()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketListFacilities()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfo, HandleRequest()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, HandleRequest(), CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, ISparkExtensionsReader

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), foreach()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), Perpetuum.Data, catch()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, foreach(), if()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, if(), OnPropertyChanging(), Clear()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), foreach(), Update(), Perpetuum.Zones.Movements

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), WriteMiningLogToSql(), if(), MiningLogHandler()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), Trade(), foreach(), TransferCredit()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), Build(), Perpetuum.AdminTool.NewRobot, StripPartRefKeys()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, ProductionSpawnComponents(), HandleRequest()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), Perpetuum.Services.TechTree, ToDictionary()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), Contains(), ToArea(), Diagonal()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), ArmorMaxProperty(), Perpetuum.Units.UnitProperties

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), GetByLevel(), if(), return()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), AddThreat(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePBSTest

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode, HandleRequest()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), Perpetuum, IFinder

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GenerateArtifacts(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, CreateDeployableItem(), PBSDeployer()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), IRandomFlockSelector

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), FreeRoamingPathFinder(), Node(), catch()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, Perpetuum.Zones.PBS, HandlePBSEvent()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListRunning()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, MarketTaxLogList, HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), MarketSetState(), Perpetuum.RequestHandlers.Markets

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, if(), foreach(), GetEnumerator(), NotOfTypeHolder()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Perpetuum.EntityFramework, Clear(), IDynamicProperty

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, IEntityVisitor, Visit()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), foreach(), HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SetPrimaryDwellTime(), InitSelector()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Enter(), AnonymousState(), Exit()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo, HandleRequest()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), _onRollback(), Create(), AnonymousEnlistmentNotification()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, catch(), ICustomDictionary, Perpetuum, GetDictionary()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, IConvertible, ConvertTo(), Perpetuum.Converters

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEnums

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), Behavior(), NeutralBehavior()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetContainer(), SetCorporation(), SetItem()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), MissionData(), Perpetuum.RequestHandlers.Missions

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), if(), IsEnoughCapacity(), GetCapacityInfo()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Perpetuum.Builders, Build()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase, HandleRequest()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay, if()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, CalculateValue(), DetectionStrengthProperty(), Perpetuum.Units.UnitProperties

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), foreach(), DrawEntriesOnBitmap(), if()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, UnitUpdatePacketBuilder(), Build()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), CharactersOnline(), Perpetuum.RequestHandlers.AdminTools

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, AccountList(), HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, ItemSupply(), if(), foreach(), GetSuppliedItem()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, ZoneServerMessage, HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), DrawRamp(), foreach(), for()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, if(), GetExternalIPAddressResponseMessage()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), return(), Perpetuum.AdminTool.Data

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetInsurance

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, Quit, HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), OnIsLoadingChanged(), foreach(), TotalOut()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), Perpetuum.Services.Relay, ILoginQueueService

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), CombineHashCodes(), Perpetuum

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), Set(), if(), return()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, GetNominalExtensionPoints(), Perpetuum.Services.ExtensionService

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), GetDecalibration(), foreach(), if()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, ZoneDebugLOS, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneRemoveObject()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), TechTreeInfo()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, Perpetuum.Host.Requests, ZoneRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), Perpetuum.Groups.Gangs, if()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), IIDGenerator, Perpetuum.IDGenerators

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), Perpetuum.Zones.Environments, EntityEnvironmentDescription(), LoadEnvironmentSql()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), WriteLog(), AttackCombatDroneAI(), if()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), ModuloBasedSelector(), Perpetuum.Selectors

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), GetResearchLevels(), Perpetuum.RequestHandlers.Production

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), if(), ConsumeAmmo(), Perpetuum.Zones.PBS

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Factory(), Update(), Stop()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), Perpetuum.Zones.Beams, BeamPacketBuilder()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), VolunteerCEORepository(), GetAll(), PerpetuumException()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, GetExpiredVolunteers(), VolunteerCEOService(), SendVolunteerStatusToMembers(), if()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinList(), HandleRequest()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, ContainerAccessChecker(), CheckAccess(), Visit(), if()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), SendWelcomeMail(), if(), SendMail()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), Remove(), GetEnumerator(), LazyDictionary()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, Perpetuum.Services.Sessions, ClearForAccount(), if()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetBuildings

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), Perpetuum.Services.Sessions, HasFreeSlot()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), if(), OnAction(), OnRepair()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), foreach(), if(), Perpetuum.Items.Templates

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CreateNewCharacter()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, catch(), HandleRequest(), if()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSettingsSet

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), if()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), Perpetuum.RequestHandlers, FreshNewsCount

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ToString(), ProductionRefreshInfo

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, Open.Nat.Upnp, GetNode(), ResponseMessageBase()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), return(), using(), if()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), Node(), if(), NormalRoamingPathFinder()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, DistortionMultiplier(), ProductionDecalibration()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture(), Dispose()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAll(), Get(), Delete(), GetAccessLevel()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnAction(), OnTargetScanned(), if()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), getWeatherState(), Update(), Perpetuum.Services.Weather

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Collect(), if(), Factory()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetLayerByType(), GetMaterialLayer(), Perpetuum.Zones.Terrains

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Activate(), Paint()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), switch(), DefaultLogEventFormatter

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), if(), OnRemoved(), Effect()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), AllianceDescription, Perpetuum.Groups.Alliances

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, Remove(), QuadTreeItem()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), AllianceGetMyInfo, Perpetuum.RequestHandlers

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), foreach(), using()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkList()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, Perpetuum.Units, PropertyOnPropertyChanged(), UnitOptionalProperty()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), ChangeApplier(), Perpetuum.AdminTool.Editing

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), GetHashCode(), Perpetuum, return()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), LockHostile(), IsHostile()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Stop(), Perpetuum.Host, if()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationLogHistory, HandleRequest()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications, HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetReputation()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneUpdateStructure

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), WriteHarvestLogToSql(), foreach(), HarvestLogHandler()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), foreach(), GetAlliedTurretsByPlayers(), Perpetuum.Zones

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPrimaryLockedTileOrThrow(), TryGetPlayer(), if(), GetPlayerByCharacterId()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListAgents()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, LongIDGenerator

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), AcceptVisitor()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelTalk()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, CharacterCorrectNick(), HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), Perpetuum.Zones.PBS, PBSEventArgs()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, ToDictionary(), Perpetuum.Services.Sparks

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), LoadAccount(), SignInRequestHandler(), Perpetuum.RequestHandlers

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), foreach(), if(), FleeAI()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), return(), if()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), AddToDictionary(), ICorePumpHandler, Perpetuum.Zones.PBS

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), OnAction(), Perpetuum.Modules

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteList, HandleRequest()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), Perpetuum.Robots.EquipmentSets, GetThresholds(), GetSetIdsForDefinition()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_recalculation_runs_inside_a_transaction(), The_cache_reload_runs_outside_any_transaction()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), Extension()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Perpetuum.Builders, Build()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), Perpetuum.Accounting, EpForActivityLogger

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MissionsModule

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), PbsModule

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), IDataRecordStepper, Perpetuum.Data

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, return(), for()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), ToInsertString(), Perpetuum, Remove()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap(), DisplaySpots()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), GetPropertyModifiers(), Perpetuum.Items

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, GameTimeObserver(), OnNext()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMultiQuery()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterClearHomeBase

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), AddProperty(), if(), MissileWeaponModule()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, ParentOf(), ContainsOrEquals(), Perpetuum.AdminTool.Entities

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Get(), Contains(), Add(), Perpetuum.Tests.Fakes.Sessions

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), Perpetuum.Zones.Terrains, if(), OnUpdating()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), ProcessCreditPayments(), AccountCreditHandler(), if()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, ILayerAction, Perpetuum.Zones.Terrains, Execute()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), SetStartCore(), PBSEgg(), DoSummon()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages, LoadAllPackagesAsync(), LoadSeasonUsageAsync()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), foreach(), ArtifactLootItems()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), Perpetuum.RequestHandlers.Socials, SocialFriendRequest, HandleRequest()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, GetRandom(), Add(), WeightedCollection, Perpetuum.Collections

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), Perpetuum, GetCommandByText()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), OnIsLoadingChanged(), catch()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations(), HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), ChannelSetPassword(), Perpetuum.RequestHandlers.Channels

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), if(), RobotTemplateRelationData()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), while(), using(), if()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRent

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, GetMyHighScores(), HandleRequest()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), GetNextPresence(), for(), NpcReinforcements()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, GetTradeInfo(), Perpetuum.Services.Trading, ToDictionary()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), if(), foreach(), GetCalibrationDefault()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, EffectsModule

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, EPBonusEvent(), HandleRequest()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetStabilityBonusThresholds

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), GetIntrusionStabilityLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), InformAffectedCharacters(), if(), GiveExtensionPointsToAccounts()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, IUsableItem, UseItem()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, AnonymousDisposable(), _dispose()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), Perpetuum, if()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, Perpetuum.RequestHandlers.Markets, using(), PerpetuumException(), HandleRequest()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Perpetuum.Network, ConnectionActivity(), IsSilentForLongerThan(), Touch()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), AddAvailablePointsToDictionary(), GetAvailablePoints(), Perpetuum.Services.TechTree

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), Perpetuum.Units, IUnitVisibility

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, OnPropertyChanging(), CalculateArmorByPercentage()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), CreateSparkFromRecord(), Get(), Perpetuum.Services.Sparks

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), foreach(), if()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), ConstructionModule(), CreateBeam()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CanDeploy(), CreateDeployableItem()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), OnValidate(), Create()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), IndustrialTarget(), OnIndustrialValueUpdated()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), foreach(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), IsInLineOfSight(), OnDebugLOS()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), CorporationSetInfo, Perpetuum.RequestHandlers.Corporations

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, SensorBoosterModule(), AddProperty(), OnApplyingEffect()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), ReprocessSessionMember(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), GetByAccountTransactionType(), Perpetuum.Accounting

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), Equals(), ToString()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), if(), SilentFor()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), CharacterSelect(), PerpetuumException()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), catch(), foreach()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), if(), PerpetuumException()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), Perpetuum.Zones.RemoteControl, if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), ArtifactSpawnRate(), PersistentArtifactGenerator()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), SetAmmo(), if()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), RandomWalkableAroundPositionFinder(), for()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), EscortCombatDroneAI(), if()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), OnError(), WebberModule()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, new(), COUNT(), EXISTS()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), ActiveAI(), foreach()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickCalibrationAttribute_Click(), if(), PickPrototypeAttribute_Click()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), if(), ExtensionResetCharacter()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels, CreateAndJoinChannel()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), SendDayTimeNotification(), RefreshCurrentDayTime()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence(), InitStateMachine()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), if(), Perpetuum.Modules.ModuleProperties

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), NewRobotRepository(), while()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), CreateItem(), return()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), Equals(), if()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), if(), foreach()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), MobileWorldTeleport(), if()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), if(), OnPropertyChanged()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), MobileStrongholdTeleport(), if()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), if(), AppendPartStats()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), Visit(), CollectProductionComponents()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), if(), return()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, Build(), foreach()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), RepathToTarget(), if()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), HomingAI(), if()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), if(), GetAffectedTargetsRecursively()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), Perpetuum.RequestHandlers, GetItemSummary

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), return(), if()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), Visit(), TradeItem()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), foreach(), if()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), if(), Flush()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), SparkRepository(), GetAll()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), if(), RefreshDerivedAsync()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, Perpetuum.EntityFramework, IEntityFactory

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), SetBalance(), OnBalanceUpdating()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), CreateMessageToClient(), using()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RiftsModule

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), if(), TechTreeUnlock()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, GetRobotInfo(), PerpetuumException(), if()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), if(), ToAggressorAI()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateTeleportColumn

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), if(), SendPacketToGang()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), NPCCheckCondition, Perpetuum.RequestHandlers.Zone

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), for(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), if(), for()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), Perpetuum.EntityFramework, RandomIDGenerator

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), if(), OnStateChange()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), if(), foreach()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), foreach(), RoamingState()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ModuleProperty(), ApplyEffectModifiers()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), OnCompleted(), action()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), LogTransaction(), Deploy()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, ToDictionary(), Perpetuum.Groups.Corporations

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), HarvestingAmountModifierProperty(), if()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), CorporationData(), Select()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Perpetuum.Comparers, Equals()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), SpawnRift(), StrongholdRiftManager()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), catch(), Perpetuum.Tests.Integration.Infrastructure

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), if(), Add()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), if(), while()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, foreach(), Build()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), PickAttributeInventory_Click(), if()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), CellCoord(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, if(), Clear(), while()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), Equals(), TimeRange()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, TryGetOptionalPropertiesForLooting(), WriteToStream(), Perpetuum.Units

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, CoreRecharger, Perpetuum.Units

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), Multiply(), ToHumanTimeString()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), if(), AddProperty()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Perpetuum.Items, Dispose()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), RawSqlChange(), BuildInsert()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), CheckForBrokenLinks(), if()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, IsOnline(), GetByCharacter(), GetByAccount()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), CalculateBarrier(), TerraformableAltitude()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs

### Community 2743 - "Entity (Community 2743)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2733 - "Entity (Community 2733)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Open.Nat, Finalizer.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2724 - "Entity (Community 2724)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Perpetuum.Zones, Visibility.cs

### Community 2725 - "Entity (Community 2725)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Open.Nat, PortMapper.cs, PortMapper.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2616 - "File (Community 2616)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, Open.Nat.Enums, ProtocolType.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): TradeState.cs, Perpetuum.Services.Trading, TradeState.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, Perpetuum.Zones.PBS, PBSEnergyState.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2754 - "Entity (Community 2754)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2757 - "Entity (Community 2757)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2747 - "Entity (Community 2747)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2751 - "Entity (Community 2751)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2746 - "Entity (Community 2746)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2749 - "Entity (Community 2749)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2753 - "Entity (Community 2753)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2755 - "Entity (Community 2755)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2758 - "Entity (Community 2758)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2759 - "Entity (Community 2759)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2750 - "Entity (Community 2750)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2756 - "Entity (Community 2756)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2760 - "Entity (Community 2760)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2761 - "Entity (Community 2761)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2752 - "Entity (Community 2752)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2745 - "Entity (Community 2745)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2748 - "Entity (Community 2748)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

