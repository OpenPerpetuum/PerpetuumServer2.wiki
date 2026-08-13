# Graph Report - src  (2026-08-13)

## Summary
- 20552 nodes · 34700 edges · 2713 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `PackItems` - 3 edges
3. `ListContainer` - 3 edges
4. `UnpackItems` - 3 edges
5. `ILootItemRepository` - 3 edges
6. `EquipmentSetRepository` - 3 edges
7. `TrashItems` - 3 edges
8. `RelocateItems` - 3 edges
9. `UnstackAmount` - 3 edges
10. `LootItemRepository` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZoneSetPlantSpeed(), ZoneSetPlantMode(), ZoneAddBlockingToLockedTiles(), UnSecure(), ZoneSetTilesConcreteB(), ZoneSetTilesConcreteA(), ZoneSetTilesAntiPlant() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, GetDebugInfo(), foreach(), for(), Build(), ApplyEffectPropertyModifiers(), ApplyPvPEffect() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteSuccessLogAllTargets(), WriteAllTargetsToSql(), while(), TryAdvanceTargetGroup(), ToString(), Perpetuum.Services.MissionEngine.Missions, OnMissionStarting() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, WriteItemTransactionLog(), SendItemErrorMessage(), SendErrorMessage(), IsRobotSelectedForCharacter(), IsPrivilegedTransactionsAllowed(), IsInTraining(), IsBlocked() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, EnlistTransaction(), CreateCombatLogger(), EnableSelfTeleport(), ClearStrongholdDespawn(), CheckDockingConditionsAndThrow(), CheckPvp(), CamouflageBonus() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, LookupPrimaryDefinitionOrSetFromPools(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), KillRandomTarget(), ItemSupplyRandomTarget(), CheckPrimaryQuantityAndThrow() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteRoleHistory(), WriteMemberHistory(), WriteRenameHistory(), SendInsuranceList(), RemoveMember(), return() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Increase(), if(), AddLoots(), Add(), AddLoot() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ToDictionary(), ScanContainerEventInfo(), ReachPositionZoneTarget(), PopNpcEventInfo(), PerpetuumException(), LockUnitEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), ReadDecimalLong(), ReadDecimalArray(), ParseValueAsArray(), parser(), ParsePosition() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, UnlockEpAndReset(), walletFactory(), PackageGenerateAll(), LogTransaction(), NotImplementedException(), GetBoostedExtensionPoints() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleEnablePvp(), HandleDeployItem(), HandleControlCommand(), HandleLockTerrain(), HandleLocalChat(), HandlePing(), HandlePutLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, ResearchRandomTarget(), ResearchMissionTarget(), RandomPointMissionTarget(), PrototypeMissionTarget(), PopNpcRandomTarget(), PopNpcMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PBSRefineryFacility(), PBSPrototyperFacility(), if(), GetSlotExtensionBonus(), DoResearchKitMerge(), CreateWithRandomEID() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, CorporationManager(), CorporationInviteInfo(), CorporateInvites, IsInJoinOrLeave(), InitCorporationLeave(), InviteCycle() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetPossibleHarvestableDefinition(), GetCombinedDefinitionFromPools(), GetLevelMultiplier(), GetArtifactFromPool(), ProcessPrimaryQuantityAsNpc(), PostLoadedAsConfigTarget(), Perpetuum.Services.MissionEngine.MissionTargets (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, UpdateWeightToSql(), SendPBSDockingBaseCreatedToProduction(), TryMovePlayerOutOfRadius(), SendPBSDockingBaseDeleteToProduction(), Perpetuum.Zones.PBS, PBSFlattenTerrain(), PBSConnection() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): Outpost.cs, OnSAPTakeOver(), IsDockingAllowed(), OnEnterZone(), OnEffectChanged(), GetFacilityLevelFromStack(), GetFacilityPointsSpent(), GetInfoDictionary() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, LineStartInMill(), LineQuery(), IsUpdateRunning(), using(), Update(), GetProductionsByFacilityAndCharacterToDictionary(), GetProductionDescription() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ReachPosition(), AdvanceTarget_Prototype(), AdvanceTarget_PopNpc(), IsBranchNeeded(), ForceComplete(), GetSuccessInfo(), GetRewardFee() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, if(), Init(), IncreaseReinforceCounter(), DecreaseReinforceCounter(), catch(), default() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetRewardItems(), GetRewardByType(), GetRequiredStandings(), GetBonusMultiplierDictionary(), FilterStartItems(), GetAgent(), TryGetAgent() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_lock_unit(), Visit_MissionTarget_find_artifact(), Visit_MissionTarget_harvest_plant(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_use_switch(), Visit_MissionTarget_use_itemsupply(), Visit_MissionTarget_teleport() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, AutoProcessSellorders(), AddDevItemsToMarket(), AddCategoryToMarket(), AddOtherStuffToGammaMarket(), GetOrThrow(), GetMaxBuyOrderCount(), GetMaxSellOrderCount() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, TrashMe(), switch(), TakeOver(), ToDictionary(), if(), GetOwnerRefundMultiplier() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, ToVector3(), ToVector2(), TotalDistance3D(), Clamp(), AddToZ(), Abs(), RotateAroundOrigo() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ShutdownState(), return(), SendModuleStateToPlayer(), ResetTimer(), if(), IdleState() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, select(), SendZoneAdvanceGroupOrder(), ScaleTargets(), GetFinalReward(), foreach(), DisplayComponents(), for() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, GetModule(), GetDebugInfo(), GetRobotComponentOrThrow(), FullCoreRecharge(), EmptyRobot(), FindModuleByCategoryFlag(), FullArmorRepair() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, HandleLocalRequest(), Factory(), Disconnect(), ForceQuit(), SessionEventHandler(), Session() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, MakeConnection(), IPBSConnectionHandler, IsAnyNodeOutsideOfNetworkRange(), return(), RemoveAllConnections(), RemoveConnectedObject() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, SendActivationMailToOnlineCharacters(), SendFinalStandingsMail(), SendIntroMail(), DeliverTierReward(), DeliverLeaderboardReward(), DeliverObjectiveReward() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, ResolveLinks(), Perpetuum.Services.MissionEngine.MissionTargets, PostLoadedAsConfigTarget(), ModifyWithRecord(), InsertMissionTargetSpot(), InsertMissionTargetForStructure(), GenerateName() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateWallMap(), CreateSlopeBitmap(), CreatePlayersMap(), CreateStructuresMap(), CreateNPCMap(), CreateMissionTargetsMap(), CreateNewFlagsMap() (+24 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, UseItem(), TryActivate(), StrongholdExitRift(), Deploy(), AcceptVisitor(), RemoveFromZone() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnPropertyChanged(), OnEffectChanged(), OnEnterZone(), CalculateCombatRange(), AcceptVisitor(), AddAssistThreat(), AddPseudoThreat() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, InsertTierClaim(), HasFutureClone(), InsertRedeemableItems(), InsertRedeemableItem(), CloneSeasonForNextIteration(), AddPoints(), AddTier() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): Mill.cs, PerpetuumException(), OnRemoveFromGame(), Perpetuum.Services.ProductionEngine.Facilities, CancelProduction(), CalculateFinalTimeMultiplier(), CalculateProductionPrice(), CalibrateLine() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetOrCreateCalibrationProgram(), GetTimeMultiplier(), GetTimeEfficiencyPercentage(), CheckOwner(), LoadById(), IsDeletable(), ListCalibratedLines() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicCorporationHangarStorage(), GetPublicContainer(), GetProductionFacilities(), GetPublicContainerWithItems(), IsInRangeOf3D(), if() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InsertDockingRightsLog(), InitStabilityListener(), InformPlayersOnZone(), values(), using(), SetProductionPoints(), SetIntrusionOwnerAndPoints() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, PeekInt(), fixed(), PeekByte(), Peek(), Skip(), ReadUtf8String(), ReadPosition() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, ToDictionary(), SendMessageToProductionEngineOnConnection(), SetProductionFacilityNodeHelper(), if(), GetFacilityLevelBase(), GetFacilityType() (+21 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetPercentageFromAdditiveComponent(), GetFacilityPoint(), GetMaterialExtensionBonus(), GetFacilityBonus(), EndProduction(), CancelProduction(), AddChild() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetRunsOnZone(), MissionTargetProduction(), MassproduceMissionTarget(), FindArtifactMissionTarget(), DockInMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, GetByContainer(), GetMaxOwnedAssignments(), GetCountInfo(), TryDeliverPossibleTransportAssignments(), SubmitTransportAssignment(), TransportAssignmentHistory(), RetrieveTransportAssignment() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, Update(), ResetLocks(), SetPrimaryLock(), while(), ProcessRemovedLocks(), Perpetuum.Zones.Locking (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetOrdersToCleanup(), GetLowestSellOrder(), GetOrdersOnCorporationLeave(), foreach(), CreateMarketOrderFromRecord(), Delete() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, SetVoteTopic(), RemoveMember(), Perpetuum.Groups.Corporations, SendInsuranceList(), OnMemberRemoved(), IsMember(), Leave() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeUpdate(), return(), SendNodeDead(), SendNodeDeployed(), Perpetuum.Zones.PBS, IsFullyConstructed() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, SendPacket(), PerpetuumException(), SendCancelLogoutPacket(), SendBeam(), HandleAuth(), Disconnect(), CancelLogout() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnDead(), Init(), IsRegistered(), ICharactersRegistered, GetProximityCheckInterval(), GetThis(), HasAccess() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, WasProgress(), StartAsync(), switch(), SendRunningMissionListAsync(), ProcessAdvamcementForOneTarget(), ProcessOneAdvancedTarget() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Container.cs, TrashItems(), SetLogging(), ToDictionary(), RebuildTree(), PerpetuumException(), Perpetuum.Containers, GetItemOrThrow() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CancelProduction(), CalculatePrototypeTimeSeconds(), CalculatePrototypePrice(), CalculateMaterialMultiplier(), StartPrototype(), RemoveStorage() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertGenxyString(), ConvertExpandoObject(), ConvertDictionary(), ConvertDecimalArray(), ConvertPoint(), ConvertLongArray(), ConvertNumber() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Character.cs, SetExtension(), LogTransaction(), PerpetuumException(), RemoveAccountIdFromCache(), WriteValueToDb(), GetPlayerRobotFromZone(), GetExtensions() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), Talk(), SetTopic(), SetPassword(), CreateChannel(), Announcement(), DeleteChannel() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RemoveViewer(), UnRegisterCharacterFromDocument(), RemoveFromAllDocuments(), AddViewer(), OnCorporationLeave(), OnDocumentTransfer() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Zone.cs, GetSessionByCharacter(), Enter(), GetPlayer(), SetGang(), profiler(), RemoveUnit(), Update() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinEntries(), foreach(), GetBulletin(), BulletinHandler, BulletinDescription, BulletinExists() (+18 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, GetResultingAmount(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetReservedItems(), GetCorporationPaidProductionsByCharacter(), SendProductionEventToCorporationMembers(), Perpetuum.Services.ProductionEngine, PerpetuumException() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetSecondaryDefinitionFromMissionItemsPool(), SetDefinitionAsNpcFromPool(), SetPrimaryDefinitionFromItemPools(), SetDefinitionAsPlantMineralFromPool(), TryCopyDefinitionFromPrimaryLinkedTarget(), TryCopyQuantityFromPrimaryLink(), SetTargetPosition_RandomTarget() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnRecurrenceGapDaysChanged(), OnEndTimeTextChanged(), OnNameChanged(), OnIsRecurringChanged(), OnCurrentStepChanged(), Next(), _onComplete() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SAP.cs, RemoveFromZone(), IsHostileFor(), Perpetuum.Zones.Intrusion, OnUpdate(), IncrementPlayerScore(), GetWinnerCorporation(), GetWinnerCorporationEid() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnDeleteFromDb(), IsCategory(), OnCommitedTransaction(), LoadParentEntity(), ToString(), TryAcceptVisitor(), Perpetuum.EntityFramework (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, return(), SpawnPortal(), SendMessage(), CommunicateAggression(), AnnouceRespawn(), AnnounceServerWide() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, MissionInProgressCollector(), Initialize(), MissionBonus(), GetRunningMissionsInfo(), RunningMissionList(), PerpetuumException(), RemoveMissionInProgress() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Stop(), SetSpeedHigh(), Start(), SetSpeedLow(), ResetState(), PlantHandler() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IsValidAttackPosition(), IndustrialAI(), if(), IsLockValidTarget(), GetValidLocks(), BuildPath() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, return(), RemoveTier(), RemoveLeaderboardReward(), RemoveObjective(), QueueSaveTier(), OnIsExportingChanged(), OnObjectiveFilterChanged() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), SetOnlineStatus(), SetPBSObjectHelper(), SetReinforceHandler(), SaveHelpersToDb(), OnUpdate() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, UpdateProperty(), using(), VisitLock(), VisitTerrainLock(), WeaponModule(), CheckAccuracy() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteHandler, Vote(), VoteCount(), VoteEntry, GetVote(), DeleteVote() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, InitMissions(), GetTargetsByProgressUpdate(), GetKioskMissionInfo(), HasAnyCachedTarget(), GetTargetsForMissionStructure(), while(), Update() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, OnSpawned(), OnEnter(), NullRoamingState(), IsValidSpawnPosition(), OnExit(), SpawnFlocks() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetChannelNameByDiscordId(), GetPublicChannels(), GetChannelsByMember(), IChannelManager, PinnedAnnouncement(), KickOrBan() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, InitSelector(), GetPrimaryHostile(), GetValidLocks(), GetPrimaryOrMostHatedHostile(), return(), IsLockValidTarget(), Perpetuum.Zones.NpcSystem.AI (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, IsUsedSlot(), GetSlotFlagMask(), GetPropertyModifier(), Initialize(), RobotComponent(), IsValidSlotTo(), MakeSlotFree() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, DrawEllipseOnPoint(), ArgumentOutOfRangeException(), CheckConditionsAroundPosition(), CleanUpOneSpot(), for(), FillEllipseOnPoint() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsurance(), GetConditions(), foreach(), GetCorporationInsurances(), SendEmptyCorporationInsuranceList(), select(), CleanUpOnCorporationLeave() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, OnInsertToDb(), Create(), GetCorporation(), GetHangarStorage(), AddLogEntry(), AcceptVisitor(), AddItem() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, AddToRunningProductions(), AddFacilityToCache(), GetFacility(), ForceEndProduction(), EndProductions(), foreach(), LoadProductionsInProgress() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), MoveItemsToStorage(), GetMaterialExtensionBonus(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), ResearchLab, Perpetuum.Services.ProductionEngine.Facilities (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAveragePriceByMarket(), GetAllDefaultMarketsEids(), foreach(), GetAllVisibleMarketsFor(), TryGetDockingBaseEidForMarketEid(), MarketHandler() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, OnTileUpdated(), OnLayerAreaUpdated(), OnAreaUpdated(), OnLayerUpdated(), TerrainUpdateMonitor(), switch() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, MineralNodeEventHandler(), InitValus(), if(), MineralNode(), GetHashCode(), Equals() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, IsMyTarget(), foreach(), GetDebugInfo(), GetTargetUnits(), TryCollectCoreConsumption(), OnWarmUpCycle(), OnOnlineStatusChanged() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyEffect(), AddInCombatWith(), switch(), SaveCombatLog(), SetCombatState(), SendError(), UpdateVisibility() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ToDictionary(), Perpetuum.Modules, switch(), SendAmmoUpdatePacketToPlayer(), LockChangedHandler(), InitState(), OnAction() (+14 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, AddExtensionPoints(), InsertPenaltyPoint(), IAccountManager, InsertExtensionRemoveLog(), GetWallet(), Perpetuum.Accounting (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, SeasonRepository(), OpenSettings(), MainViewModel(), OnCurrentModeChanged(), Logout(), EconomyMarketHealthRepository(), CommitAsync() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): Item.cs, return(), OnPropertyChanged(), PropertyModifierCollectionFactory(), Perpetuum.Items, GetPropertyModifier(), Item, GetOrThrow() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddEquipmentSetsMergeAsync(), AddActivityRatesAsync(), AddEquipmentSetMembersAsync(), var(), Perpetuum.AdminTool.Export, return() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), PickAttributeChassis_Click(), PickAttributeHead_Click(), Perpetuum.AdminTool.Views, if(), Close() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetMineralLayerOrThrow(), GetAvailablePlantTypes(), GetAvailableMineralTypes(), ForEachAreaInclusive(), GetMaterialTypeAtPosition(), DamageToPlant(), BuildLayerUpdatePacket() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpCoreUserNodeState(), VisitWarmUpState(), WarmUpRawCoreState(), VisitEnergyState(), Update(), Perpetuum.Zones.PBS, Init() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, PerpetuumException(), InitPossibleMinerals(), InitMissionResolveInfos(), MissionDataCache(), GetPeriodicMissions(), if(), InitGeoscanDocuments() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, TryGetConstructionRadius(), SendPacketToWitnessPlayers(), Perpetuum.Units, KillAll(), SpreadAssistThreatToNpcs(), IsPlaceableOutsideOfDockingbaseRange(), GetTransmitRadius() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, lock(), IsConstructionUp(), Init(), IsNodeOrphaned(), using(), Perpetuum.Zones.PBS, RemoveFromZone() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, CheckBonusExpire(), AdministrateNewMission(), CacheRunningMissions(), catch(), SpawnStartItemsForConfigMissions(), MissionExpireCycle(), SetMissionBonus() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, GetPrimaryUnitLock(), IsAttackable(), IsValidAttackPosition(), FindNewAttackPositionAsync(), FillModuleActivators(), Enter() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, SendCommandWithTransportAssignmentsAndContainer(), RetrieveToBasePublicContainer(), return(), PerpetuumException(), UpdateToDb(), ToPrivateDictionary(), TakeCollateral() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, IsInLockingRange(), GetSecondaryLocks(), InitLockHander(), GetPrimaryLock(), SubscribeLockEvents(), ResetLocks() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, Init(), GenerateMissionAtLocationReport(), GetStandingData(), ForEachTargetDoSomethingByType(), MissionHelper, InsertDynamicArtifacts(), InsertMissionTargetTypeToSql() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, OnUpdateToDb(), OnEnterZone(), OnDead(), OnRemovedFromZone(), ToDictionary(), SetOnlineStatus(), SendNodeUpdate() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, Equals(), CheckRoleAndThrowIfFailed(), CheckPasswordAndThrowIfMismatch(), CreateNotificationMessage(), SetTopic(), ToDictionary(), switch() (+12 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), action(), CheckKillDistance(), Commit(), Clone(), ProcessAll(), Perpetuum.Zones.Terrains (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Pack(), if(), HaveAllEnablerExtensions(), Initialize(), using(), foreach() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CashIn(), CashInMarketFee(), Init(), InsertGammaPlasmaOrders(), if(), GetMaxReactorPlasmaPrice() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, catch(), GetExternalIPAsync(), DeletePortMapAsync(), GetAllMappingsAsync(), CreatePortMapAsync(), while() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, UnixTimeStampToDateTime(), SteamEncryptedAppTicket_GetUserVariableData(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_GetTicketSteamID(), ISteamManager (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, TryCollectCoreConsumption(), ToDictionary(), return(), PBSActiveObjectAction(), OnUpdate(), OnOnlineStatusChanged(), Perpetuum.Zones.PBS.HighwayNode (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, return(), LogDockingBaseLoot(), InsertPBSLog(), PushPlayersFromPosition(), DoTerraformProtectionForEgg(), CheckZoneForDeployment(), CheckRangeToOtherBases() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, ReleaseRemoteChannel(), Update(), ProcessNewChannels(), ProcessReleasedChannels(), foreach(), CloseAllChannels() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): Mission.cs, GenerateMyDictionary(), Filter(), CollectMyTargets(), foreach(), RandomMission(), ToString(), ToDictionary() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), PinCodePacketBuilder(), PutLoots(), lock(), foreach() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, GetOnlineMembers(), Gang(), GetGangData(), GetMembers(), Factory(), Perpetuum.Groups.Gangs (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckPlayerState(), CheckContainerType(), CheckFieldTerminalRange(), CheckContainer(), GetPlayer(), CheckPvpState() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, MessageInfo, foreach(), if(), lock(), SendToAccount(), ProcessMessageQueue() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, switch(), OnAction(), Perpetuum.Modules, OnGathererMaterial(), if(), HarvesterModule() (+11 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, SpawnRandom(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, ResetSpawnTimer(), foreach(), GetRandom() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, RemoveDespawnEffect(), UnitDespawnerCanApplyEffect(), ToString(), TryReApplyDespawnEffect(), IUnitDespawnHelper, HasEffectOrPending() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithOverrideRelations(), WithPoints(), WithSapDefinition(), IsSystemGenerated(), StabilityAffectBuilder() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, GetNearestNode(), AcceptVisitor(), CreateNode(), for(), Perpetuum.Zones.Terrains.Materials.Minerals, RemoveNode(), Update() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, BuildChatAnnouncement(), Abbreviate(), BuildTopicFromState(), for(), SapStateAnnouncer(), Strip() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToGatheringIndustrialDroneAI(), return(), RunModules(), ToAggressorAI(), ToEscortIndustrialDroneAI(), ToHomeAI() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Init(), MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, return(), ToString(), Timeout() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, if(), ApplyDespawn(), DoDespawnAction(), OnPlayerExitZone(), OnPlayerAddToZone(), IStrongholdPlayerStateManager (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToBool(), RotateLeft(), SplitIntoChunks(), RotateRight(), ToFixedFloat(), while(), unchecked() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IsEveryNTurn(), DropLootFromSecondaryDefinition(), GetAttachedDisplayOrderForContainer(), GetAttachedDisplayOrderForNpc(), SendReportToMissionEngine(), SpawnNpcOnSuccess(), Perpetuum.Services.MissionEngine.MissionTargets (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneSourceChanged(), SaveAsync(), Perpetuum.AdminTool.ViewModels, OnCloneLegChanged(), SeedTranslations(), nameof(), OnCloneHeadChanged() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, AppendAllLines(), MoveFile(), ReadAllBytes(), if(), Perpetuum.IO, ToString() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, IsHealthOnMaximum(), IsPlantOnMaximumState(), HealPlant(), if(), GetHealthRatio(), Clear() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Get(), DeleteAll(), Delete(), ILootItemRepository, GetAll() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithException(), ToCharacter(), ToClient(), WithEmpty(), ToOnlineCharacters(), WithOk(), WrapToResult() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, Perpetuum.AdminTool.Export, while(), VarName(), if(), foreach(), AddTechTreeAsync() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): Npc.cs, return(), OnEnterZone(), Perpetuum.Zones.NpcSystem, OnDead(), AcceptVisitor(), GetTagger(), HandleNpcDead() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CreateAndConfigureRcu(), GetSpawnPosition(), if(), HasFreeBandwidthFor(), OnAction(), Perpetuum.Modules (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, TerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), GetSlopeFromBuffer(), ITerraformingOperation, VisitLevelTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogActivation(), HandleServerWideEpBooster(), HandleSparkTeleportDevice(), if(), using(), LogRandomItemCreated() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): Container.cs, foreach(), catch(), CreateAndAddItem(), AddLogEntry(), using(), RemoveItemOrThrow(), Save() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadFacilityEidsFromActiveZones(), InsertComponentToSql(), LoadAllLiveFacilityEids(), InsertProductionComponentsForRobotComponent(), SearchForAvailableComponents(), ReserveComponents_noSQL(), ProductionLogInsert() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, AspMvcActionAttribute(), HtmlAttributeValueAttribute(), AspMvcControllerAttribute(), ContractAnnotationAttribute(), BaseTypeRequiredAttribute(), PathReferenceAttribute() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, RepairItems(), return(), GetRepairPrice(), GetDockingBase(), GetMaterialExtensionBonus(), GetFacilityInfo() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Perpetuum.EntityFramework, LoadByOwner(), LoadTree(), LoadRawTree(), Insert(), GetFirstLevelChildrenByOwner() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), LootItem(), GetByDefinition(), IsEmpty(), if() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, ToString(), Node(), Perpetuum.PathFinders, OnPathFinderDebug(), HasPath(), for() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), SnapshotFriendlyPositions(), ToHomeAI(), ToAggressorAI(), ScoreCandidate(), IsValidSupportPosition(), RunModules() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), OnSelectedCategoryNodeChanged(), MatchesFilter(), OnIsLoadingChanged(), OnFilterTextChanged(), ExportEntityAsync(), ApplySelectedCategoryToCurrentRow() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): Market.cs, InsertVendorSellOrder(), GetDockingBase(), if(), GetTaxChangeLogger(), BuyOrderFulfilledToCharacter(), AddCentralBank(), PayOutToSeller() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ToWarmUpState(), PostCoreSubtract(), OnWarmUpCycle(), ToActiveState(), OnActiveCycle(), GetCoreDemand(), GetKickStartCoreRatio() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitRandomMission(), Perpetuum.Services.MissionEngine.Missions, SelectRewards(), VisitMission(), CollectStandingChanges(), CalculateFinalReward() (+9 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, ConsumeAmmo(), AddProperty(), catch(), CalculateEp(), using(), UpdateProperty(), switch() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DoExtractMinerals(), catch(), CheckEnablerEffect(), CreateBeam(), if(), for() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionStructureTarget() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, Delay(), CancelAfter(), ContainsIgnoreCase(), ToPrintableXml(), ReadAsMany(), return(), string() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextLong(), NextString(), NextInt(), NextFloat(), Perpetuum, return() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, ReferenceEquals(), Perpetuum.Zones, PlayerTimeout(), PopulateNewSessionlessPlayers(), RemoveFromZone(), SessionlessPlayerTimeout() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, FindSpawnPosition(), ExpireWave(), ComputeFieldPercentConsumed(), CheckState(), CleanupAllAttackers(), GetNextWave() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, Init(), if(), GetNpcLootInfos(), GetIntrusionLootInfos(), LootGeneratorItemInfo() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), SetRegistration(), UpdateOwnerToSql(), UpdateValidUntil(), OnCreateTerraformProject(), ReadBody(), Rent() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), GetFiles(), CreateDirectory(), CreatePath(), Exists(), ReadAllLines() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, ToDictionary(), SetItemName(), SetAllowDelete(), PerpetuumException(), SetRandomName(), Perpetuum.Containers (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, if(), AsDamaged(), AsRepackaged(), Build(), Create() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Enter(), CleanUpState(), CollectCoreConsumption(), EmitState(), OnEnterZone(), GetTargetUnits() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, MakeRelic(), GetNextRelicType(), if(), foreach(), RollNextSpawnTime(), Start() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Cancel(), ToDictionary(), ToString(), Perpetuum.Services.MarketEngine, MarketOrder(), PayBackBuyOrder() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, if(), catch(), AbortMissionByRequest(), FindMissionInProgress(), NpcPresenceExpired(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUpdate(), IsHostileFor(), OnUnitLockStateChanged(), OnBeforeRemovedFromZone(), using(), SetTurretType() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, RemoveFlock(), ResetDynamicDespawnTimer(), OnFlockAdded(), DynamicPresenceExtended(), if(), ExpiringPresence() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), ToString(), SpawnAllMembers(), RemoveAllMembersFromZone(), switch(), SpawnOriginSelector(), GetHomePosition() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidateTile(), ValidatePlants(), SetBlockInfo(), SpawnPlants(), SetPlantInfo(), RenewMaterial(), GrowPlants() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, SetSelectableSpotAmount(), SetFindRadius(), Save(), Perpetuum.Services.MissionEngine, Init(), GetMissionSpotsFromUnitsOnZone(), GetStaticObjectsFromZone() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, SentryTurret(), UpdateVisibility(), UpdateUnitVisibility(), Perpetuum.Zones.RemoteControl, IsHostile(), AcceptVisitor() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), if(), GenerateNewFlagsMap(), CreateAltitudeBitmap(), CreatePlantMap(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic() (+8 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadActiveLast7DaysAsync(), LoadAllSeasonsAsync(), LoadActivityRatesAsync(), LoadTop10LeaderboardAsync(), LoadTiersAsync(), LoadTierDistributionAsync(), LoadTodaysDailyObjectivesAsync() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), LoadAll(), LoadDefinitionConfigs(), Perpetuum.EntityFramework, GetEnablerAndRequiredExtensions(), GetByEid() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteFloatBytes(), WriteDecimal(), WriteEscapedString(), WriteArray(), ToString(), Dispose(), Perpetuum.GenXY (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ContainsOrPending(), CanApplyEffect(), AddEffect(), Apply(), Perpetuum.Zones.Effects, GetEffectByToken(), GetEffectsByCategory() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithTargetSelector(), WithRadiusModifier(), WithRadius(), WithToken(), SetType(), WithCorporationEid(), WithDurationModifier() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateTier(), BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildDeactivate(), BuildDeleteTier(), BuildDeleteObjective(), BuildActivate() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, if(), foreach(), for(), SpawnRandomFlock(), RandomFlockSpawner(), RemoveFlock() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Abbreviate(), BuildChatAnnouncement(), BuildTopicFromState(), Perpetuum.Services.EventServices.EventProcessors, Strip(), switch(), UpdateState() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, FindRelicPosition(), catch(), GetNextRelicType(), ForceSpawnRelicAt(), Perpetuum.Services.Relics, IsSpawnTooClose(), MakeRelic() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Packet(), CreatePacketHeader(), if(), CombatLogPacket(), AppendInt(), AppendByte() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, OnAction(), CalculateValue(), if(), ConsumeAmmo(), BlobEmissionProperty(), BlobEmissionModulatorModule() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, IsEmail(), GetLines(), if(), IsAttributeName(), AllowExtras(), AllowAscii() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), if(), foreach(), BuildTreeFromList(), Delete(), while() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, Perpetuum.Services.Weather, OnSubscribe(), GetRandomWeather(), if(), Subscribe(), WeatherInfo() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, DeleteAllSparkTeleports(), CreateSparkTeleport(), Perpetuum.Services.Sparks.Teleports, GetMaxSparkTeleportCount(), GetCostFromSparkTeleports(), GetSparkTeleportDescriptionInfos() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, OnRemovedFromZone(), Init(), IsAlive(), isLifeSpanExpired(), GetPosition(), BuildAndAddToZone(), AbstractRelic (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, while(), Set(), SetMany(), SetAll(), ToString(), Perpetuum.Zones.Terrains (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, MatchesFilter(), CanExport(), ExportTemplateAsync(), Discard(), TryAddNew(), RobotTemplatesViewModel(), RemoveRow() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), Equals(), ArgumentOutOfRangeException(), ThrowIfZero(), ThrowIfNotNull(), ThrowIfTrue() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), Perpetuum.Services.MissionEngine, RunTestParallel(), MissionResolveTester(), catch(), EnqueSuccesLogInfo() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Update(), Start(), Stop(), return(), RefreshPBSFacility() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, lock(), HandleRequest_real(), foreach(), GetSlopeFromBuffer(), HandleRequest(), ZoneTerraformTest, TryDoOperationAndCheckAffectedBySlope() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetDespawnTime(), Perpetuum.Zones.Teleporting, OnUpdate(), SetCooldownInterval(), MobileTeleport(), GetTeleportDescriptions() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), RecalculateNowAsync(), QueueSave(), ReloadAsync(), EconomyInsuranceViewModel(), CanRecalculate() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, RemoveUserUnit(), RemoveUnit(), UpdateDefaultUnit(), Perpetuum.Zones.ZoneEntityRepositories, if() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, foreach(), ExpireWave(), CleanupAllAttackers(), FindSpawnPosition(), CheckReinforcements(), CheckMessage() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, ReloadAsync(), OnSelectedRowChanged(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), catch(), FlocksViewModel() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), ApplyEffect(), GetTargetUnits(), foreach(), FieldStealthEffectGenerator() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): Gate.cs, GetUnitsWithinRange2D(), AcceptVisitor(), GetDebugInfo(), OnRemovedFromZone(), OnDamageTaken(), IsVisible(), OnEnterZone() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, InitializeComponent(), if(), catch(), RobotTemplatesView(), OnValidateClick(), OnStructuredEditClick() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetUnlockedSpark(), GetUnlockedSparkData(), IsSparkUnlocked(), Perpetuum.Services.Sparks, DeactivateSpark(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark() (+7 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, ReadModules(), OnHeadDefinitionChanged(), OnLegDefinitionChanged(), RobotTemplateEditorViewModel(), Perpetuum.AdminTool.ViewModels, TrySerialize(), while() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToDictionary(), TryGet(), if(), Perpetuum.EntityFramework, ToString(), GetByEid() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, CreateStandingInfoFromRecord(), StandingRepository, InsertStandingLog(), StandingInfo(), Perpetuum.Services.Standing, InsertOrUpdate() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetFreelancerCorporation(), DefaultCorporation(), GetBySchool(), GetDockingBase(), GetDockingBaseEid(), AddMember() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), NormalizeNoise(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, MineralNodeGeneratorBase(), switch(), CreateMineralNode(), IsValid() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, Perpetuum.Units.FieldTerminals, OnRemovedFromZone(), GetPublicContainer(), if(), GetFieldTerminalInfo(), UseItem() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, catch(), TryAddNew(), SaveAll(), ResolveName(), SuggestNextDefinition(), RemoveSelected(), ReloadAsync() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, InitStateMachine(), IGrowingPresence, if(), LoadFlocks(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), SimpleTileTerraformingOperation(), LevelTerraformingOperation(), OnAction(), Perpetuum.Modules.Terraforming, PerpetuumException() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, ModifyOptimalRange(), Perpetuum.Modules.Weapons, UpdateCleanDamages(), UpdateAllProperties(), Initialize() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, return(), IsMember(), PrivateAlliance, Perpetuum.Groups.Alliances, LoadCorporationsFromDb(), GetOrThrow() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectAdded(), InitCollection(), OnZoneEffectRemoved(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), ZoneEffectHandler() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): Area.cs, GetHashCode(), GetPositions(), FromRectangle(), GetOffset(), GetRandomPosition(), Position(), Point() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), MoveToFolderById(), MineralScanResultRepository(), Perpetuum.Zones.Scanning.Results, InsertOrThrow(), CreateFromRecord() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, HasMembers(), GetAllByCharacter(), Get(), GetAllChannelNamesByCharacter(), Delete(), ChannelMemberRepository (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DrawDecorEnvironment(), DeleteDecor(), DecorObjectsToDictionary(), DeleteDecorSql(), SpreadDecorChanges(), Perpetuum.Zones.Decors (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetSourceRange(), SetLandingSpot(), SetId(), SetListable(), SetDescription(), SelectTypeByZones(), if() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnAddKeyClick(), InitializeComponent(), foreach(), while(), TranslationsView(), Perpetuum.AdminTool.Views, OnVmPropertyChanged() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoReader(), RelicSpawnInfo(), Position(), if(), GetRate(), GetAll() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): Egg.cs, StartProgressBar(), SendBeamToPlayer(), Validate(), UseItem(), AcceptVisitor(), CheckSummoners(), ClearSummoners() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, Activate(), RedeemableItem(), ToDictionary(), SetRedeemed(), RedeemPackBySelection(), ListGoodiePacks(), GetAll() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, SetPosition(), RelicInfo(), ToDictionary(), GetByNameFromDB(), GetByIDFromDB(), CreateRelicInfoFromRecord() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, WarmUpEnergyState(), SaveToDb(), RemoveCurrentEffect(), OnEffectRemoved(), if(), OnEffectChanged(), Init() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RemoveMember(), OnThresholdPropertyChanged(), LoadSetDetailAsync(), CreateSet() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreateWaveState(), CreateDelayState(), CreatePortalState(), SpawnFlock(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, WriteStandingLog(), StandingInfo(), TryGetStanding(), Remove(), ToDictionary(), Perpetuum.Services.Standing, GetStandingLogs() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddLeaderboard(), Perpetuum.Services.Channels.ChatCommands, SeasonActivate(), SeasonForceEnd(), SeasonAddTier(), SeasonAddRate(), SeasonDeactivate() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), RegisterDebugHandler(), PathFinderDebugHandler(), PathFinderNode(), Perpetuum.PathFinders, PathFinderNodePassableHandler() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, GetAll(), Delete(), foreach(), for(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, using(), SeasonRepository(), if(), return(), TierDistributionRow(), public(), INSERT() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, GetMaxLevelForPresence(), EscalationInfo, GetFlocksForPresenceLevel(), foreach(), GetByPresence(), IEscalatingPresenceFlockSelector (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), SelectScreenFriendly(), IsAtScreenTarget(), IsValidCoverPosition(), Point(), Perpetuum.Zones.NpcSystem.AI, FindCoverPosition() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, ChangeLeader(), CreateGang(), RemoveMember(), SetRole(), OnGangMemberRemoved(), if() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), RemoveSelected(), ResolveEntityName(), ReloadAsync(), ResolveTemplateName(), RobotTemplateRelationsViewModel(), TryAddNew() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetDockingBase(), foreach(), GetItemShop(), GetDefaultDockingBases(), LoadUnitOrThrow(), Perpetuum.Units.DockingBases, GetStationService() (+6 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, LookUpTargetFromConfig(), CheckTargetForForgeAndThrowIfFailed(), IsBetterThanOther(), if(), CalibrationProgram(), OnInsertToDb() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), UpdateProgess(), PlayerItemProgress, Perpetuum.Zones.Intrusion, SubmitItem(), UpdateOrDeleteItem(), IsInRangeOf3D() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Position(), IsWalkableForNpc(), IsWalkable(), Perpetuum.Zones, GetZ(), if() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, CloseUdpClients(), AnalyseReceivedResponse(), catch(), while(), Search(), RaiseDeviceFound() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, SetLoots(), ToDebugDictionary(), SetAlive(), PopRelic(), Init(), IRelic (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnAction(), ItemPropertyModifier(), if(), foreach(), AddProperty(), Perpetuum.Modules.RemoteControl (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), UpdatePseudoThreats(), return(), if(), LookingForHostiles(), foreach(), RecalculateOptimalCombatRange() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, AddBasketItem(), Perpetuum.AdminTool.ViewModels, foreach(), EconomyMarketHealthViewModel(), OnIsLoadingChanged(), if() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, SteamManager(), GetContainer(), Perpetuum.Bootstrapper, Init(), Start(), PerpetuumBootstrapper, WriteCommandsToFile() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Subscribe(), OnCompleted(), OnNext(), OnSubscribe(), Perpetuum.Reactive, OnError() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, foreach(), catch(), CheckRequiredArgLength(), CheckZoneId(), ChatCommand(), SwitchZoneDegrade(), if() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AnyMissionOfCategotryRunning(), IsMissionCurrentlyRunning(), NofRunningMissions(), MissionInProgressCollector, GetMissionsInProgress(), Reset() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository(), var(), while(), Perpetuum.AdminTool.Economy, return(), LoadPriceIndexAsync() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, NpcSpawnEventHandler(), HandleMessage(), GetHomePos(), CleanupAllAttackers(), FindSpawnPosition() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, LoadSelectedDetailAsync(), AddItem(), DeletePackage(), LoadAsync(), BuildEnglishNameMap(), SaveNewPackage(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, GeoScannerModule(), AddProperty(), AddEffectModifier(), ConsumeAmmo(), CalculateValue(), switch() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): Area.cs, Distance(), Clamp(), Equals(), for(), Contains(), Union(), Slice() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, HardcodedLookUp(), Factory(), DoTeleport(), GetCharacterWizardInfo(), foreach(), CharacterWizardInfo() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DrawDecorEnvironment(), DecorObjectsToDictionary(), DeleteDecorSql(), DeleteDecor(), InsertDecorSql(), SpreadDecorDelete(), SpreadDecorChanges() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, if(), ProcessLayerActions(), lock(), Perpetuum.Zones.Terrains.Materials.Minerals, catch(), Stop() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, ReleaseSessionMappings(), Open.Nat, ReleaseAll(), RenewMappings(), NatDiscoverer, DiscoverDevicesAsync() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): Position.cs, GetUlongHashCode(), if(), IsInRangeOf2D(), IsWithinRangeOf2D(), Point(), while(), for() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, CollectMissionSpots(), ArgumentOutOfRangeException(), Update(), Factory(), Perpetuum.Services.MissionEngine, DoBeams() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, SpawnRequiredComponentsAdmin(), ProcessComponentRequirement(), ScaleComponents(), SearchForAvailableComponents(), Perpetuum.Services.ProductionEngine, GetPrototypeDefinition(), Factory() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, EnqueueNewUpdates(), DequeueNewUpdates(), UpdateHolderCell(), UpdateGrid(), TerrainUpdateNotifier(), if() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), foreach(), BuildSummary(), Cancel(), CanSave(), Perpetuum.AdminTool.ViewModels, nameof() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, SendStateToAll(), if(), CreateShutdownTask(), Perpetuum.Host, HostShutDownManager(), StartShutdown() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, if(), catch(), DeleteMail(), foreach(), WriteMailToTargets(), OpenMail() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, CheckLinearPath(), FindPassablePointInRadius(), DoAoeDamageAsync(), DoAoeDamage(), FindWalkableArea(), UpdateCorporation(), ToWorldPosition() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadTree(), GetName(), LoadRawTree(), LoadByOwner(), Insert(), Update(), Perpetuum.EntityFramework (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, InRange(), HandleRequest(), CheckPvpState(), CheckFieldTerminalRange(), GetFieldTerminal(), if() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, OnProcessOutputRawData(), OnProcessOutputPacketData(), fixed(), OnDisconnected(), IsConnected(), StartSending() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, return(), IsCategory(), IsUniqueCategoryFlags(), Perpetuum, IsCategoryExists(), GetCategoryFlagsMask() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Get(), IsOnline(), foreach(), OnConnectionAccepted(), OnSessionDisconnected(), Contains(), using() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, if(), Close(), PickCalibrationCategory_Click(), Perpetuum.AdminTool.Views, PickCalibrationAttribute_Click(), NewItemDialog() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, RemoveSelected(), PresencesViewModel(), ResolveSpawnName(), SaveAll(), ReloadAsync(), catch(), OnSelectedRowChanged() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetByAlliance(), GetAllianceName(), GetAllianceEidByCorporationEid(), Perpetuum.Groups.Corporations, LoadCorporationInfo(), IsAllianceDefault(), GetPureCorporationFromAllianceByPostFix() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Update(), NullMineralNodeRepository, Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), foreach() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateBeam(), CreateAlignedDebugBeam(), builderAction(), CreateBeams(), SendBeamsToPlayer() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, IsAnyRole(), GetAllianceInfo(), GetAllRoles(), if(), GetAllianceEidByFractionString(), switch() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadConfigAsync(), foreach(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), LoadNicFlowAsync(), LoadOrdersAsync(), LoadPricingTraceAsync() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ItemPropertyModifier(), AddOverheatEffect(), Increase(), Decrease(), if(), switch() (+5 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, PauseProduction(), if(), ProductionInProgressRepository(), ResumeProduction(), ProductionInProgress(), GetAllByFacility(), foreach() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetTeleportColumns(), GetBuildingsDictionaryForCharacter(), GetStaticUnits(), Perpetuum.Zones, IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), IsUnitWithCategoryInRange() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), NetworkMapVisibility(), OnSave(), PBSTerritorialVisibilityHelper(), Perpetuum.Zones.PBS (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetRenewRequired(), OnApplyingEffect(), if(), RemoveEffect(), Perpetuum.Modules.EffectModules, ApplyEffect() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, foreach(), catch(), Factory(), EnqueuePlayer(), RemovePlayer(), ProcessQueueAsync(), QueueItem (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, SetRole(), Perpetuum.Groups.Gangs, GetGangByMember(), GetGang(), IGangManager, JoinMember() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MissionReward(), MissionStandingRequirement(), MissionStandingChange(), MissionProgressUpdate (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Serialize(), IServerInfoManager, Perpetuum.Services.Relay, SaveServerInfoToDb(), PostCurrentServerInfoToWebService(), ServerInfoManager() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshake(), Perpetuum.Network, OnReceived(), Send(), SendAsync(), if() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, foreach(), AddToDictionary(), AppendToPacket(), ToPropertyModifier(), Perpetuum.Items, ToDebugString(), ToDictionary() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckContainerType(), CheckActiveModules(), CheckCombatState(), using(), UnequipAmmo, CheckPvpState() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, foreach(), FloodFill(), for(), if(), GetCellCoordIndex(), GetCells() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, IEntityDefaultReader, GetByEid(), GetByCategoryFlags(), GetDefinitionsByCategoryFlag(), GetByName(), Get() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateInteractionBeam(), AcceptVisitor(), CanUseAndCheckError(), catch(), Use(), OnUpdate(), Update() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, if(), ModifyCycleTime(), ModifyFalloff(), ModifyOptimalRange(), GetParentRobot() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendPacket(), ResetLogoutTimer(), SendBeam(), SendBeamIfVisible(), Perpetuum.Zones, EnqueueLayerUpdates() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithBulletTime(), Beam(), Perpetuum.Zones.Beams, IBeamBuilder, Build(), WithType(), WithState() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetSpecificMappingAsync(), GetExternalIPAsync(), for(), GetAllMappingsAsync(), UnregisterMapping(), ReleaseSessionMappings(), if() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, EnqueueLayerUpdates(), CancelLogout(), SendPacket(), ResetLogoutTimer(), SendBeam(), Perpetuum.Zones (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), CreateWarmUpEnergyState(), AcceptVisitor(), CreateActiveEnergyState(), ToDictionary(), OnEnterZone(), Perpetuum.Zones.PBS.ProductionNodes (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, CheckDefinitionRelatedConditionsOrThrow(), catch(), GetConstructionRadius(), Perpetuum.Zones.PBS, OnEnterZone(), OnRemovedFromZone(), OnDead() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, using(), Update(), Refresh(), Stop(), RefreshAsync(), Start() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, InitializeComponent(), if(), while(), Perpetuum.AdminTool.Views, OnRemoveClick(), OnReloadClick() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, HasCommandBotPrimaryLock(), AcceptVisitor(), IsDetected(), IsHostileFor(), UpdateVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, if(), PublicCorporationHangarStorage(), PerpetuumException(), Perpetuum.Containers, GetParentDockingBase(), CorporationHangarRentInfo (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), TargetSelectionValidator(), LoadAllValidators(), ITargetSelectionValidator, Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ValidateSelectedPoints() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), DrawEllipseOnPoint(), ArgumentOutOfRangeException(), DrawMissionTargetLog(), while(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, foreach(), GetConfigMissionsByCategoryAndLevel(), CollectMyMissions(), if(), Perpetuum.Services.MissionEngine.Missions, MissionAgent() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, OnUpdate(), IsMedicineLeft(), Initialize(), Kill(), OnEnterZone(), WallHealer, GetWallHealerRadius() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, if(), EconomySnapshotService, catch(), TakeSnapshotAsync(), Start(), Perpetuum.Services.Economy (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, ToString(), Perpetuum.Zones.NpcSystem.SapAttackers, GetNextPresence(), HasActivePresence(), NotImplementedException(), if() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, InitContainer(), foreach(), if(), catch(), Stop(), InitGame(), return() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetPosition(), foreach(), GetExclusionCategories(), GetDestinations(), GetDestination(), ToString(), IN() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Update(), Pop(), Perpetuum.StateMachines, Push(), StackFSM, OnStateChanged() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, GetDisplayType(), Perpetuum.Zones.PBS.Connections, return(), InsertToDb(), ToDictionary(), UpdateWeightToSql(), Equals() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), OnArmorChanged(), Perpetuum.Units, return(), SetFlag(), UnitStates() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdatePlayerVisibility(), IsVisible(), IsInRangeOf3D(), Perpetuum.Units, IsDetected(), GetVisibility() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Clear(), AddOrUpdateIndustrialTargetWithValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, GetMostValuableTarget(), if(), IndustrialValueManager (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RefineQuery(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, Refine(), RealMaxSlotsPerCharacter(), return() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, CorporateHangarFolder, AcceptVisitor(), AddItem(), return(), if(), OnLoadFromDb() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, ListMails(), DeleteMail(), DeleteFolder(), using(), SendWelcomeMailBeginTutorial(), OpenMail(), NewMailCount() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, ToInsertString(), IsDBNull(), RecordsToDictionary(), Perpetuum.Data, RecordToDictionary(), GetValue(), default() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadAsync(), LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), Perpetuum.AdminTool.Economy, LoadTop10Async(), LoadTotalNicAsync() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, return(), MineralConfiguration, Perpetuum.Zones.Terrains.Materials.Minerals, ReadAll(), MineralConfigurationReader, IMineralConfiguration (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SendDeviceCreated(), IsAllProbesVisible(), OnUnitsFound(), ReloadRegistration(), OnDeviceDead(), SetDespawnTime(), GetRegisteredCharacters() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), using(), if(), HandleRequest(), CheckCombatState() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, if(), HandleRequest(), RelocateItems, using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, IsLocalRadiusClearForBase(), FindSpawnPosition(), foreach(), CheckTimer(), SpawnNextWave(), NextWaveReady(), SetSpawnDelay() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), CreateFlock(), ClearFlocks(), AddDebugInfoToDictionary(), ToString(), Perpetuum.Zones.NpcSystem.Presences, ToDictionary() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindNextRoamingPosition(), CalculateCost(), CompareTo(), Distance(), IsRoamingPosition(), GetHashCode(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): Damage.cs, Damage(), Build(), CalculateDamages(), CalculatePlantDamages(), WithDamages(), DamageInfo(), Perpetuum.Modules.Weapons (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetExtensionPrerequireTree(), GetRequiredExtensions(), GetPrerequiredExtensionsOf(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), Extension() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), BuildRenameSet(), Perpetuum.AdminTool.EquipmentSets, BuildUpsertThreshold(), BuildInsertSet(), BuildInsertMember() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), GetNearestPoint(), DirectionTo(), FloodFill(), Distance(), ToVector2(), OffsetInDirection() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), UnstackAmount, using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetStarterMaster(), GetRandomDummyDecoyOthers(), GetRelatedTemplateOrDefault(), GetRelatedTemplate(), GetRandomIndustrialNpc(), Perpetuum.Items.Templates (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToAll(), SendToCharacters(), SendToCharacter(), SendToAccount(), Perpetuum (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetLandMineEids(), Corporation, Get(), Create(), return(), GetOrThrow() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitSingleTileTerraformingOperation(), using(), VisitLevelTerraformingOperation(), VisitBlurTerraformingOperation(), Update(), Point(), Factory() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Build(), AddItemInfo(), AddEntityInfo(), Perpetuum.RequestHandlers, GetEntityDefaults(), InfoBuilder() (+4 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), ShouldStopFleeing(), FillModuleActivators(), ComputeRetreatDistance() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetForZone(), GetZoneConfig(), GetMaxRifts(), CreateZoneRiftConfigFromRecord(), GetMaxLevel(), ZoneRiftConfig() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, if(), CreateSocketsAndAddGateways(), foreach(), Discover(), catch(), PmpNatDevice() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, if(), AddProcess(), foreach(), RemoveFirstProcess(), RemoveProcess(), Stop() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), BuildUpnpNatDeviceInfo(), CreateUdpClients(), switch(), lock(), ReadXmlResponse(), Open.Nat.Upnp (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), TryGetMinSlope(), TryGetMaxHomeRange(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), FindNextRoamingPosition(), foreach() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, catch(), PwdBox_PasswordChanged(), OnTestClick(), InitializeComponent(), if(), OnSaveClick() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), Perpetuum.Items, ResetToDefaultValue(), NormalizeExtensionBonus(), ToString(), ArgumentOutOfRangeException(), Add() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, catch(), ExecuteAsync(), if(), Perpetuum.ServerService2, StartServer(), StopServer() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), OnUpdate(), PostCoreSubtract(), ToDictionary(), Perpetuum.Zones.PBS.ArmorRepairers, OnEnterZone(), CreateWarmUpEnergyState() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, AddProcess(), Stop(), foreach(), Perpetuum.Threading.Process, Start(), CompositeProcess() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingLogs(), GetReputationFor(), ReloadStandingForCharacter(), SetStanding(), IStandingHandler, Perpetuum.Services.Standing (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), Clear(), Remove(), GetOrAddHostile(), foreach(), if() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, GetColorBySpotType(), DrawEllipseOnPoint(), ArgumentOutOfRangeException(), foreach(), DrawWorstSpotsMap(), switch() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, AddIfChanged(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), BuildStatChanges(), ComputeChanges() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, return(), ToString(), if(), Perpetuum, ToDictionary(), GetHashCode() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, OnEffectChanged(), ContainsToken(), if(), EffectHandler(), foreach(), RemoveEffects(), while() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PerpetuumException(), GetHarvestedAmountPerCycle(), HarvestPlant(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, switch() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Update(), Insert(), GetGangIDByMember(), DeleteMember(), Perpetuum.Groups.Gangs, GetAll(), Get() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadInsuranceCoverageAsync(), Perpetuum.AdminTool.Economy, LoadNicOutLast30Async(), LoadAsync(), LoadRawmatLast30Async(), if() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, CollectEnvironmentData(), CollectBlockingHeight(), ToPosition(), ToDictionary(), Tile, Perpetuum.Zones.Environments, SampleEnvironment() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, OutpostRelicManager(), for(), GetNextRelicType(), MakeRelic(), if(), Perpetuum.Services.Relics (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), PerpetuumException(), if(), LogTransaction(), GetMemberRole(), CanTransfer(), return() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, foreach(), Add(), Clear(), BeamService(), Subscribe(), Perpetuum.Zones.Beams (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Insert(), GetAll(), GetAccessLevel(), GetBySteamId(), Delete(), Update(), PerpetuumException() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): Egg.cs, Update(), WaitForSummonersState(), Summoner(), OnSummonSuccess(), Enter(), if(), foreach() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), while(), OnRemoveClick(), FlocksView(), InitializeComponent() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), ConvertIntArray(), ConvertLong(), if(), foreach(), ConvertFloat(), converter() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), OnBuild(), OnValidate(), Perpetuum.Items.Templates, ModulesFromDictionary(), ItemsFromDictionary(), CreateFromDictionary() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetClosest(), CombatTargetSelectionStrategy(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetRandom(), TargetPropagatedPrimary() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Area(), Perpetuum.Collections.Spatial, GetHashCode(), IsNeighbouring(), ComputeDistrict(), GetNeighbours(), FromXY() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildUpdatePackage(), foreach(), RawSqlChange(), Perpetuum.AdminTool.Packages, BuildInsertPackageWithItems(), BuildInsertPackageItem() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, if(), CheckFacilitySlots(), CreateSystemStorage(), foreach(), GetDockingBase(), GetStorage(), GetPricePerSecond() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): SAP.cs, SAPPlayerInfo(), foreach(), OnTakeOver(), OnRemove(), if(), SendSAPPlayerInfoPacketToPlayer(), using() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), FindParentEntitiesVm(), EntityDetailView(), Perpetuum.AdminTool.Views, OnPickCategoryClick(), OnDiscardClick(), OnDeleteEntityClick() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, CreateRelicZoneConfigFromRecord(), RelicZoneConfigReader(), GetZoneConfig(), GetZoneRelicConfiguration(), RelicZoneConfig(), Perpetuum.Services.Relics (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, InsertOrUpdate(), DeleteNeutralStandings(), GetAll(), GetStandingForCharacter(), GetStandingLogs(), Perpetuum.Services.Standing (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnFlockAdded(), Log(), OnUpdate(), OnFlockRemoved(), foreach(), AddFlock() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, UpdateVisibility(), UpdateUnitVisibility(), IsQualifyingTarget(), IsDetected(), if(), IsInRangeOf3D() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), SendModuleErrorToPlayer(), ModifyValueByOptimalRange(), if(), GetLineOfSight(), CreateBeam(), HandleOffensivePVPCheck() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, if(), BlobEffectProperty(), BlobHandler(), CalculateValue(), ApplyBlobPenalty(), UpdateBlob() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Log(), Perpetuum.Zones.CombatLogs, Save(), Update(), Factory(), catch() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), Perpetuum.EntityFramework, return(), TierInfo(), if(), Equals() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, RemoveFromZone(), OnBeforeRemovedFromZone(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl, OnUpdate(), SetCommandRobot(), SetBandwidthUsage() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Perpetuum.Services.Channels, Log(), MemberLeft(), MemberJoin(), if(), ChannelLoggerFactory() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), ToAggressorAI(), ReturnToHomePosition(), UpdateIndustrialTarget(), WriteLog() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, HasMembers(), GetAllByCharacter(), Get(), Delete(), Update(), Insert() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, Perpetuum.Services.ExtensionService, SelectById(), GetLevel(), TryGet(), if(), GetAll() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Services.TechTree, Perpetuum.Log, ToDictionary(), LogEventBase() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, SetRole(), Perpetuum.Groups.Corporations, IsAnyRole(), HasAllRoles(), CleanUpHangarAccess(), GetRelatedRemoveAccess(), GetHighestContainerAccess() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), CalculateHashCode(), foreach(), Perpetuum.Data, while(), Update() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ScanItems(), Visit(), Perpetuum.Zones.Scanning.Modules, ContainerScannerModule, OnTargetScanned(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), IntrusionHelper, DoSiegeCorporationSharePayOut(), GetMySitesLog(), foreach(), DoSiegeCorporationSharePayOutAsync() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), OnPropertyChanged(), Perpetuum.Units, GetUpdatedProperties(), Add() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Generate(), foreach(), for(), SplittableLootGenerator(), GetInfos(), if() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, SetupEffect(), OnAction(), ConsumePlasma(), if(), NoxModule() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, TimedProcess(), ToAsync(), while(), ToCompositeProcess(), if(), AsTimed() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToDictionary(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, switch(), Init(), FromRecord(), ContainerLocator (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), AddComponent(), foreach(), LoadFromClone(), UpdateCategory(), RemoveComponent() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), Perpetuum.Zones.PlantTools, using(), return(), PerpetuumException(), GetTargetPlantType(), CountNonDiagonalPlants() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, GetTeleportDescriptions(), GetSourceList(), AcceptVisitor(), ToDictionary(), OnEnterZone(), TeleportColumn() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): Module.cs, GetPropertyModifier(), AcceptVisitor(), BuildModuleInfoPacket(), SimulateRobotPropertyModifiers(), ToDictionary(), UpdateProperty(), Perpetuum.Modules (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, using(), Factory(), BoundingArea(), SubmitMore(), IsPointWithinRange(), Perpetuum.Zones.PBS, Start() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToString(), if(), OnHandleMissionEvent(), ToDictionary(), ProgressCounter(), HandleMissionEvent(), AttachToUnit() (+3 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, ApplySnapshot(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), OnPropertyChanged() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, UpdateRelics(), while(), using(), RefreshBeam(), AddRelicToZone(), DoGetRelicListDictionary(), if() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, AddUnit(), GetPlayer(), IZone, Enter(), GetUnit() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, GetPropertyModifier(), InitProperties(), Perpetuum.Robots, UpdateRelatedProperties(), CheckPowerGridForModule(), CheckCpuForModule(), CamouflageUpdate() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), for(), Encrypt(), Rc4(), lock(), Decrypt() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Initialize(), RemoveModPropertyRow(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, LoadFromClone(), AddModPropertyRow() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), Perpetuum.Services.MarketEngine, CreditActivator(), ExtensionPointActivator(), Activate(), if() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, if(), foreach(), HandleRequest(), ToDictionary(), ZoneSector, Perpetuum.RequestHandlers (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), Perpetuum.Services.MarketEngine, CleanUp(), foreach(), if(), catch() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonPackageItem, SeasonObjective, SeasonCharacterPoints, SeasonTier, SeasonLeaderboardReward, SeasonActivityRate (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Start(), Perpetuum.Services.EventServices, Update(), while(), Stop(), Log(), foreach() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), DeleteArtifact(), DeleteArtifactsByMissionGuid(), ArtifactRepository() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, AddConfigRow(), HasDuplicateConfigColumns(), if(), foreach(), LoadFromClone(), RemoveConfigRow() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, if(), GetWinnerPlantTypeBasedOnFertility(), GetPlantRule(), GetSpreadingBasedWinnerPlantType(), GetPlantInfoForClient() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Bit(), Describe(), IsSet(), if(), Perpetuum.AdminTool.Entities (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Save(), InvalidOperationException(), RemoveRow(), Load(), Perpetuum.AdminTool.Translations, TryAddLanguage(), while() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, EnergyStateFactory(), if(), IsHostile(), Enter(), ActiveCoreState(), WarmUpCoreState(), PBSTurret() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), if(), AddProperty(), OnError(), OnApplyingEffect() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, ReadLock(), TimeoutException(), Write(), Read(), WriteLock(), if() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, if(), AreaBomb, foreach(), AcceptVisitor(), OnSummonSuccess(), Perpetuum.Zones.Eggs (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendAttackAlert(), if(), OnOnlineStatusChanged(), ForceDeconstruct(), OnConstructionLevelChanged(), OnOrphanedStateChanged(), SendNodeUpdate() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, SubtractFromWallet(), GetWallet(), AddToWallet(), if(), CharacterWalletHelper(), Perpetuum.Accounting.Characters (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Perpetuum.Services.Relay, RelayInfoBuilder(), if(), ToDictionary(), RelayInfo, Build() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Initialize(), AddRow(), foreach(), ExtensionPickItem(), HasDuplicates(), RemoveRow() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Get(), DeleteByID(), Insert() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, SetOnlineStatus(), OnInsertToDb(), OnLoadFromDb(), OnUpdateToDb(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction(), ExtractWithinRange() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendGuid(), AppendByte(), AppendByteArray(), BinaryStream(), AppendLong(), for(), if() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), BaseInfoToDictionary(), OnCompletedTransaction(), foreach(), Entity(), OnEnlistTransaction(), if() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, ConsumeAmmo(), AddChild(), ClearChildren(), CheckLoadableAmmo(), InitAmmo(), VisitAmmo(), Perpetuum.Modules (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, while(), Perpetuum.Log.Loggers, foreach(), FileLogger(), Factory(), Flush() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, IsPublic(), GetFormula(), if(), GetDefaultValue(), AggregateFieldExtensions(), switch() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), MissionTargetSuccessInfoGenerator(), if(), PickClosestTerminalForProduction(), foreach(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoForArtifact() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ToString(), ResetDynamicDespawnTimer(), RemoveFlock(), foreach(), OnFlockAllMembersDead(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnUpdate() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, Perpetuum.Accounting, AccountWallet(), OnBalanceUpdating(), GetBalance(), if(), OnCommited() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, HandleRequest(), using(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), Perpetuum.Robots, LoadRobotOrThrow(), if(), RobotHelper(), LoadRobot() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToIntArray(), ToLong(), RobotTemplateEditorRepository(), while(), ToInt(), LoadAllAsync() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, using(), switch(), SocialConfirmPendingFriendRequest (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, AddProperty(), if(), SetupEffect(), ShieldGeneratorModule() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, HandleRequest(), if(), SendAllPresetsToCharacter(), Sender(), Perpetuum.RequestHandlers.FittingPreset, CorporationFittingPresetRepository() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Perpetuum.Zones.RemoteControl, catch(), foreach(), OnBeforeRemovedFromZone(), OnUpdate(), IsHostileFor(), using() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), foreach(), IsCategoryMatch(), ObjectiveFilterOption(), OnPropertyChanged(), if(), BuildMaterialLists() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetProductionDuration(), GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram(), IsItemResearchable(), GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), IsPrototypeDefinition() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Perpetuum.Players, ProcessQueue(), Start(), Stop(), IsUpdateValid(), EnqueueMove() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawBlockingByDefinition(), Perpetuum.Zones, ZoneExtensions, DrawEnvironmentByUnit(), DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentForDecor(), BlockingInfo() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, Perpetuum.Services.ProductionEngine.Facilities, GetInsuranceDays(), InsuranceQuery(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), GetFeeExtensionBonus(), RealMaxSlotsPerCharacter() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, AuthorizedCorpOfficers(), IsDeconstructAllowed(), Kill(), JoinChannel(), foreach(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): Item.cs, StackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), GetBasePropertyModifier(), if(), CanStackTo(), UpdateAllProperties() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, for(), return(), if(), Perpetuum, Profiler, CreateUpdateProfiler() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlantSeedDeployer(), IsPositionValidForPlantingOrThrow(), IsWallAmountMatch(), PlaceConcreteOrThrow(), IsWallConditionsMatch(), if(), for() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), OnTick(), OnRemoved(), Perpetuum.Zones.Effects, GetTargets(), if() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, DeleteFromDb(), WriteLog(), TransportAssignment(), PaybackReward(), PaybackHalfCollateral(), PaybackCollateral(), if() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, return(), ProductionLine(), LoadByProductionId(), SetRounds(), if(), CalculateDecalibrationPenalty(), CreateFromRecord() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdatePrimaryTarget(), SetLockForHostile(), ProcessHostiles(), UpdateHostiles(), if(), SetPrimaryUpdateDelay(), CombatAI() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnLogoutClick(), OnCommitClick(), Perpetuum.AdminTool.Views, MainWindow(), OnOpenSettingsClick(), Close() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, TradeAccept(), if(), HandleRequest(), Perpetuum.RequestHandlers.Trades, lock(), CheckTradersAndThrowIfFailed() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Traverse(), GetHashCode(), GetEnablerExtension(), ToString(), Perpetuum.Services.TechTree, ToDictionary(), CreateFromDataRecord() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, ToString(), GetRunningMissionsSql(), Perpetuum.Services.MissionEngine.Missions, LoadZoneTargets(), Init(), SetCurrentTargetOrder(), CreateFromRecord() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, if(), Dispose(), BeamBuilder(), Beam(), BeamExpiredCallback(), Start() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, ToPosition(), Vector2(), SqrDistance(), for(), foreach(), if(), GetNeighbours() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, TeleportDescriptionRepository(), in(), Perpetuum.Zones.Teleporting, if(), GetAll(), Insert() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, ApplySnapshot(), EntityDefaultRow(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, if(), Encrypt(), GetCharacterFromEncryptedTicket(), CreateAndEncryptFor(), using(), TryDecrypt() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, AddToFinishedMissions(), GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, if() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, foreach(), AddBonus(), ActiveBonuses(), GetBonusWithConditions(), MissionBonusCollector, RemoveBonus() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, Perpetuum.RequestHandlers.Zone, Clear(), if(), for(), foreach() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildReinforcePacket(), GetRandomModifier(), CalculateTime(), if(), Perpetuum.Zones.Scanning.Scanners, foreach() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, return(), DbConnectionFactory(), Perpetuum.Data, ExecuteSingleRow(), ExecuteNonQuery(), CommandText(), using() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), GetNodes(), QuadTreeNode(), Perpetuum.Collections.Spatial, GetItems(), if() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), MarketModifyOrder(), if(), catch(), foreach(), BackgroundProcess() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), while(), OnReceived(), TcpConnection(), OnHandleSocketException(), if(), Disconnect() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetAllByDockingBase(), Delete(), GetAllByCharacter(), GetAll(), Get(), Perpetuum.Services.Sparks.Teleports, Update() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AddProperty(), AcceptVisitor(), UnitVisibility(), ModifyValueByReactorRadiation(), Perpetuum.Modules, OnError(), OnAction() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IReadOnlyRepository, Delete(), Insert(), GetAll(), Get(), Perpetuum (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): Layer.cs, GetArea(), CopyFromStreamToArea(), fixed(), CopyAreaToByteArray(), Perpetuum.Zones.Terrains, if(), SetValue() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, TakeOverCeoRole(), Perpetuum.Groups.Corporations, ClearVolunteer(), GetExpiredVolunteers(), GetVolunteer(), AddVolunteer() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Insert(), if(), GetAll(), Delete(), foreach(), Update() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, InitializeComponent(), if(), EquipmentSetsView(), Perpetuum.AdminTool.Views, OnAddMemberClick(), OnFirstLoaded() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Load(), if(), foreach(), WeatherEventListener(), StrongholdPlayerStateManager(), ZonesModule (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), PmpNatDevice(), GetExternalIPAsync(), GetAllMappingsAsync(), Open.Nat.Pmp, catch(), GetSpecificMappingAsync() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ZoneConfigurationReader(), ToDictionary(), foreach(), GetAll(), IZoneConfigurationReader, Perpetuum.Zones (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, OnSpawning(), FindSpawnPosition(), ExpireWave(), CheckState(), GetNextWave(), GetActiveReinforcments(), CheckMessage() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, CreateTransaction(), action(), Perpetuum.Data, using(), Query(), TransactionScope() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): Flock.cs, LootGenerator(), CreateMemberInZone(), Flock(), Log(), AddMember(), if(), RemoveMember() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), AffectedTile(), DequeueTerraformingOperations(), ProcessAffectedPositions(), TerraformHandler(), SendAffectedPositions(), if() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), OnNewEntityClick(), OnReloadClick(), InitializeComponent() (+2 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, ContainerFinder(), if(), ContainerMover, HandleRequest(), foreach() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), NpcReinforcementWave(), IsActivePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem, SelectOptimalLockTargetFor(), OnUnitLockStateChanged(), OnUnitVisibilityUpdated(), UpdateUnitVisibility() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, if(), IdleAI(), ToAggressorAI(), ToHomeAI() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), MarketAddCategory(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, if(), OnPropertyChanged(), OnActivityTypeChanged(), OnPointsPerUnitChanged(), OnUnitScaleChanged() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, AcceptVisitor(), if(), OnAction(), Perpetuum.Modules, RemoteArmorRepairModule(), OnRepair() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), if(), CreateInteractionBeam(), CreateSuccessBeam(), AcceptVisitor() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionToVector(), DistanceFalloff(), TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), Perpetuum, DistanceFromLineSegment(), DirectionTo() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Perpetuum.EntityFramework, Clear(), EntityDynamicProperties, Contains(), return(), Set(), ToGenxyString() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), Perpetuum.Accounting.Characters, CharacterWallet(), OnCommited(), OnBalanceUpdating(), GetBalance() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, CheckExtensions(), if(), ItemEnablerExtensionChecker(), Check(), CheckItemEnablerExtensions() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, catch(), EnqueueAccount(), Start(), RefreshQueue(), Perpetuum.Services.Relay, foreach(), Stop() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), CreateGarden(), foreach(), SetConcreteCircle(), Perpetuum.Zones.Terrains, ClearConcreteCircle(), action() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, ToDictionary(), PBSCoreTransmitter(), PBSActiveObjectAction(), AcceptVisitor(), GetDebugInfo() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, AsyncProcess(), while(), if(), Stop(), Update(), Perpetuum.Threading.Process (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, if(), HandleCombatEvent(), CombatSummary(), Factory(), ToDictionary(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), ChannelBanRepository, IsBanned(), Ban(), Perpetuum.Services.Channels, GetBannedCharacters() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, DeactivatePresence(), ReferenceEquals(), SapAttackerPresence(), SetActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ToString() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetAllSchoolExtensions(), GetAllMajorExtensions(), foreach(), GetAllCorporationExtensions(), GetExtensions() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), CreateBitmap(), CreatePassableBitmap(), Perpetuum.Zones, SaveBitmap(), if() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, DirectMessenger(), ChatEcho(), Perpetuum.Services.EventServices, NpcChatEcho(), if(), using() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), RemoveSelectedStat(), OnRowChanged(), EntityDetailViewModel(), AddStat(), Discard(), EnqueueDelete() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), FormatConfigValue(), if(), RawSqlChange(), foreach(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, QueueSave(), LoadAsync(), if(), AutoMarketConfigViewModel(), foreach() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, Perpetuum.Zones.Effects, GetEffectDefaultModifiers(), foreach(), GetEffectInfo(), GetEffectDefaultModifiersDictionary(), GetEffectInfosDictionary() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Start(), ForceSpawnRelicAt(), GetRelicListDictionary(), IRelicManager, Perpetuum.Services.Relics, Update() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.22
Nodes (9): Gate.cs, for(), DeleteAndCleanUp(), OpenOrClose(), HasAccess(), using(), if(), UseGateWithCharacter() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), SetOwner(), SaveToDb(), IntrusionSiteInfo(), if(), Get() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, Perpetuum.Zones.Terrains, SetFlags(), return(), Equals(), HasFlags() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), GetConfigMissionsByCategoryAndLevel(), IsConfigMissionAvailable(), IsMissionRunningWithThisCategory(), IsCollectorAvailable(), IsMissionRunningWithThisCategoryAndLevel(), CheckTutorialMissions() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), SimpleSwitch, Use(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, AcceptVisitor() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), foreach(), Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), GetApplications(), GetApplicationsByCharacter() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IChannelBanRepository, UnBan(), UnBanAll(), GetBannedCharacters(), Perpetuum.Services.Channels, IsBanned() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), if(), RareMaterialHandler(), RareMaterialInfo(), foreach() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), foreach(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), if() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), foreach(), BuildInsert(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), if() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUpdate(), AcceptVisitor(), GetNoticedUnits(), IsInRangeOf3D(), LandMine, OnUnitsFound(), Perpetuum.Zones.LandMines (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), GetAll(), GetAllByAccount(), NotImplementedException(), Perpetuum.Accounting.Characters, Get() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), FromObject(), Perpetuum.GenXY, GetHashCode(), IsEmpty(), FromDictionary(), ToString() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, Perpetuum.AdminTool.Common, LookupCache, foreach(), RefreshEntitiesAsync(), while(), RefreshTemplatesAsync() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, GetEntry(), Perpetuum.Services.ItemShop, IsInOperationRange(), ItemShopEntry(), foreach(), CreateItemShopEntryFromRecord(), Buy() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnReloadClick(), RequestBack(), SeasonsView(), Perpetuum.AdminTool.Views, InitializeComponent(), if() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), EnsureLock(), BuildPath(), SupportAI(), UpdateMovement(), RunSupportModules(), while() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, NotSupportedException(), while(), MappingException(), if(), CreatePortMapAsync(), DeletePortMapAsync(), CreatePortMapListen() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, Perpetuum.Groups.Gangs, GetGangIDByMember(), InsertMember(), IGangRepository, DeleteMember(), UpdateLeader() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, foreach(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, CalculateBufferOffset(), ZoneSmooth (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), SetData(), if(), Create(), foreach(), PerpetuumException() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, NpcDeathLogEvent, if(), GetHistory(), WriteLogEventToDb(), Write(), Perpetuum.Players (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, GetTargets(), OnRemoved(), OnTick(), Perpetuum.Zones.Effects, ToString(), foreach(), AuraEffect (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnShowPackagesChanged(), SeasonsViewModel(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, foreach(), BackToList(), OnIsInDetailChanged() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), GetMembers(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, GetFlock(), foreach() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterApproachAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterPatrolAI(), if(), Update() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, LoadAsync(), CanRefreshNow(), catch(), AutoMarketViewModel(), RefreshNow(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), return(), if(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), Create() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, AddNode(), WriteLog(), GenerateNewNode(), if(), GetNodesByArea(), RunAction(), TryGetNode() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCharacters(), SetupMessageSender(), ToCorporation(), WithError(), SetCommand(), MessageBuilder(), if() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportUse(), using(), PerpetuumException(), HandleRequest(), CheckExtensionLevelAndThrowIfFailed() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), Update(), Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), Stop(), Start(), MarketAutoOrdersManager (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CombatLogSaver(), foreach(), Save(), Perpetuum.Zones.CombatLogs, if(), SaveParticipantsToDb() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, Perpetuum.RequestHandlers.Zone, using(), VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport(), GetTeleportDescription(), GetTeleport(), CreateTeleportStrategy() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, EnergyStateFactory(), ActiveEnergyState(), if(), WarmUpEnergyState(), RefreshAll(), PBSHighwayNode(), foreach() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, RobotTemplateRelations(), Perpetuum.Items.Templates, Init(), GetAll(), foreach(), Get() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Perpetuum.Zones.Effects, EffectToken(), GetHashCode(), Equals(), NewToken(), if() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), if(), Perpetuum.Robots.Fitting, FittingPreset(), ToDictionary(), ModuleInfo() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, if(), foreach(), PowerGridProperty(), SimulateFitting(), CalculateValue(), CpuProperty(), AddProperty() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), foreach(), Perpetuum.Zones.Artifacts.Scanners, CreateLoots(), if(), Scan() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), ComputeBulkChanges(), foreach(), if() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), Insert(), Perpetuum.Services.Channels, Delete(), Channel(), ChannelRepository() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), foreach(), AdministerDelivery(), PrepareDeliverOneAssignment(), if(), catch(), using() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): Mission.cs, if(), ArgumentOutOfRangeException(), GetSlimInfo(), GenerateMissionFromRecord(), switch(), LoadIssuer(), Mission() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, if(), catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.PBS, using() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, Perpetuum.Zones, RemovePlayer(), LoadPlayerAndSendReply(), SendReplyCommand(), EnqueuePlayer(), GetQueueInfoDictionary() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneRemoteRepairAmount(), ModifyDroneArmorMax(), ModifyDroneDamage(), ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount(), Initialize(), AcceptVisitor() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), GetRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter(), Perpetuum.Zones.ProximityProbes, WriteRegistersToDb(), ClearMembersFromSql() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), SetValue(), OnPropertyChanged(), CalculateValue(), OnAfterPropertyChanging(), NullProperty(), if() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, foreach(), if(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), Perpetuum.AdminTool.Editing (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, foreach(), if(), RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, BuildDelete() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, HasValidLoots(), RelicLootReader, IRelicLoot, GetRelicLoots(), Perpetuum.Services.Relics, foreach(), CreateRelicLootFromRecord() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnOkClick(), InitializeComponent(), OnDoubleClick(), CategoryFlagsPickerWindow() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, GetDamageBuilder(), switch(), UpdateProperty(), Perpetuum.Modules.Weapons, ApplyEffectModifiers(), AcceptVisitor(), CheckAccuracy() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, GetOrAddStandingHolder(), foreach(), OnStandingUpdated(), StandingHandler(), SetStanding(), StandingsHolder(), SendStandingDataChangedToHosts() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, ApplyEffect(), Perpetuum.Zones.FieldEffectGenerators, foreach(), GetTargetUnits(), OnUpdate(), CheckDeploymentAndThrow(), OnEnterZone() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), GetResearchLevelByDefinition(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), if(), GetResearchLevel() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, UpdateMovement(), WriteLog(), while(), PruneInactiveHostiles(), foreach(), CoveringAI(), BuildPath() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Perpetuum.Timers, action(), IsPassed(), IntervalTimer(), if(), Update() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllianceEidByPostFix(), GetAllDefaultCorporationEid(), if(), SelectOpposingAlliance(), LoadAllianceInfo(), IsCorporationDefault(), GetIndustrialCorpByAlliance() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, Open.Nat.Utils, UnicastAddresses(), ipExtractor(), IPAddresses(), GatewayAddresses(), DnsAddresses() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), AcceptVisitor(), LockEventHandler(), Cancel(), Lock(), Perpetuum.Zones.Locking.Locks, Update() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditBalance(), SetCharacter(), Perpetuum.Common.Loggers.Transaction, Build(), SetInvolvedCharacter(), SetCreditChange(), SetTransactionType() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), PublicContainer, if(), AcceptVisitor(), CreateWithRandomEID(), GetOrThrow() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Stop(), Update(), Start(), EndEvent(), SetEvent(), GetBonus(), GetTimeRemained() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, ReprocessSession(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine, foreach(), AddMember(), Factory() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ToString(), NonPersistentArtifactInfo(), if(), GenerateArtifactInfo(), ArtifactInfo() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, using(), ZonePBSFixOrphaned, Perpetuum.RequestHandlers.Zone, if(), catch(), foreach() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemDone(), Redeem(), CreateFromRecord(), GoodiePackHandler(), if(), foreach(), for() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), Perpetuum.Modules.EffectModules, if(), EccmModule(), GetProperties(), CreateEffect() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone(), ApplyEffect(), CheckDeploymentAndThrow(), foreach(), GetTargetUnits() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, IEventProcessor, NotImplementedException(), OnError(), OnCompleted(), HandleMessage() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), Perpetuum.RequestHandlers, CreateItemRequestHandler(), HandleRequest(), CreateItem(), if() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, ToSha1(), AuthenticateAsync(), AuthOutcome, Authenticator(), catch(), if() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, CoinQuantity(), Perpetuum.Services.MissionEngine.Missions, ToString(), IsExistingIndex(), foreach(), LoadIssuer(), CheckConsistency() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, return(), Perpetuum.Bootstrapper.Modules, LoggerCache(), ChannelLogger(), if(), Load() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, CanRefresh(), catch(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), foreach() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveRow(), AddRow(), foreach(), HasDuplicateFields(), Initialize() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), SeasonSnapshot, SeasonRow(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, switch(), Perpetuum.Bootstrapper.Modules, if(), foreach(), ArgumentOutOfRangeException() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), ToDictionary(), Perpetuum.Services.Social, RemoveFriend(), GetFriendSocialState(), GetFriends() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, WriteLog(), values(), if(), CreateLogEventFromRecord(), GetLogEventRecords(), GetAll() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, GetTrade(), ClearTrade(), lock(), AddTrade(), if() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSReprocessEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRefineryEnablerNode, PBSResearchLabEnablerNode, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), PBSStandingController(), Perpetuum.Zones.PBS, IHaveStandingLimit, if(), AddStandingInfoToDictonary() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), OnMineralScanned(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners, foreach(), if() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, Prepare(), VisitTerraformingOperation(), return(), if(), ProcessAreaHelper(), DoTerraform(), AcceptVisitor() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), switch(), ProductionComponent(), EffectiveAmount(), IsSkipped(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, DiscordPinStateRepository, return(), if(), Perpetuum.Services.EventServices, public(), Upsert()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), if(), GenerateNoise(), foreach(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseGrowthState(), GrowthState(), if(), for(), GrowSpawnState(), OnSpawned(), NPCBaseSpawnState()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), Perpetuum.Zones.Terrains, Equals(), BlockingInfo(), HasFlags(), SetFlags()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel(), if(), BitItem(), foreach(), ComposeValue(), Perpetuum.AdminTool.ViewModels

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), return(), Perpetuum.AdminTool.Export, ExportAsync(), ParsePartIds(), PartRef(), var()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, MissionForceAbort(), if(), CharacterCleaner(), CleanUp(), ProductionAbort()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, GetXmlDocument(), foreach(), BuildMessageBody(), catch(), BuildHttpWebRequest(), MappingException()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Update(), Visit(), TryActiveModule()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), foreach(), AddFlockRowWindow(), InitializeComponent(), OnCancelClick()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketTradeListViewModel(), LoadAsync(), AddItem(), catch(), QueueSave(), Remove()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterSelfDestructAI(), if(), Enter(), Update(), RepathToTarget()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), AppendTopScoresToPacket(), GetPlayersInSAPRange(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, OnUpdate()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, GetAll(), CreateMtProductFromRecord(), Get(), MtProductRepository, Perpetuum.Accounting, if()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), AddLanguageWindow(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), PerpetuumException()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, TradeBegin(), if()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), Close(), if(), Perpetuum.AdminTool.Views, SeasonWizardWindow(), OnFinishOrNextClick()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), IChannelRepository, GetAll(), Delete(), Insert()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, OnCategoryFlagsChanged(), BasicPanelViewModel(), OnDefinitionNameChanged(), Perpetuum.AdminTool.NewItem, LoadFromClone(), SuggestName(), SuggestDescriptionToken()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), HandleRequest(), GateSetName, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), using(), KioskSubmitItem, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, if(), InitializeComponent(), OnAddClick(), AddSetThresholdWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddPresenceRowWindow(), foreach(), OnAddClick()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, if(), HandleRequest(), GetMissionLog(), RecordToMissionHistory(), MissionLogList, Perpetuum.RequestHandlers.Missions

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), Perpetuum.Network, ListenerHelper(), catch(), AcceptSocketCallback(), if()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, GetAll()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks, Get(), LoadAllConfig(), Insert(), foreach()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), EquipModule(), foreach(), ChangeModule(), IsRobotAllowed(), return(), InitModules()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Exit(), AttackHostile(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToActiveAI(), SelectPrimaryTarget(), Update()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), SetPrimaryUpdateDelay(), if(), BuildPath(), CombatDroneAI(), SetLock(), UpdatePrimaryTarget()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, if(), GetTrainingCorporation(), AcceptVisitor(), return(), TrainingDockingBase()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), OnQueueChanged(), if(), lock(), LoadPlayerAndSendReply(), while(), SendReplyCommand()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, if(), foreach(), MarketRobotPriceWriter(), WriteRobotPrices(), Update()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), DeleteInsurance(), if(), DeleteAndInform(), InsuranceHelper(), return(), IsInsured()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleport(), DoTeleportAsync(), Factory(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), if()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), GetHistory(), Format(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, LogEventFormatter()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), if(), BuildScanResultPacket(), foreach(), UnitScannerModule, ScanItems()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateSuccessBeam(), catch(), AcceptVisitor(), CreateInteractionBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), while(), StartAsync(), AdminMissionStartByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), StartMission()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, MissionLocation(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), if(), Visit(), UpdatePositionById(), PerpetuumException()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsArtifact(), MissionTargetRewardCalculator(), Log(), if(), PayReward(), PayQuantityAndReward(), PayAsMineral()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), ProductionCost, Perpetuum.Services.ProductionEngine

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Add(), Delete(), ISafeSpawnPointsRepository

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), if()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnRemoved(), GangEffect, if(), GetTargets(), OnTick(), Perpetuum.Zones.Effects

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), RandomPassablePositionFinder(), if(), FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Reset(), Perpetuum.Timers, Update(), TimeKeeper(), Start()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), if(), Build(), EffectBuilder(), foreach(), WithDuration()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, CalculateValue(), if(), IsRelated(), SpeedMaxProperty(), switch()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, TechTreeService(), GetUnlockedNodes(), AddInfoToDictionary(), GetInfo(), NodeUnlocked()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), foreach(), CalculateValue(), if(), UnitProperty(), Perpetuum.Units

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, if(), ExpiringLosHolder(), GetLineOfSight(), ResetLineOfSight(), UnitVisibility(), Perpetuum.Units

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, DeleteRelatedExtensions(), foreach(), Perpetuum.Services.Sparks, Spark, ToDictionary(), SetRelatedExtensions()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), for(), GetAngle(), Perpetuum, LineTo(), IsInRange()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), return(), Clamp(), if(), IsInRange(), IsApproximatelyEqual(), IsZero()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), CreateArtifactFromRecord(), GetArtifactLoots(), GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), Perpetuum.Zones.Artifacts.Generators, GetNextArtifactType(), FindArtifactPosition(), GenerateArtifacts(), foreach(), HasArtifacts()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), foreach(), GetAdditiveComponent(), GetMaterialExtensionBonus(), GetFacilityInfo(), return(), Perpetuum.Services.ProductionEngine.Facilities

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, PerpetuumException(), CheckTargetConsistency(), if(), Log(), SetTargetPosition_ConfigTarget(), switch(), ResetMyDictionary()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), if(), IsHostile(), EnqueueKill(), SearchForMissionOwnerAndSubmitKill(), SetEP(), Npc()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, SetOutpost(), PopRelic(), BuildAndAddToZone(), Perpetuum.Services.Relics, if()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), if(), HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, RegisterDamage(), SetupEffect(), switch(), Perpetuum.Modules.AdaptiveAlloy, Unequip(), SetRenewRequired(), while()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), IndustrialRemoteControllerModule(), AddProperty(), CreateAndConfigureRcu(), if(), Perpetuum.Modules

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, GetHistory(), CorporationLogger(), Factory(), WriteLogEventToDb(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), ToCharacters(), Perpetuum.Players.ExtensionMethods, foreach(), SendEndProgressBar(), SendPacket()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadRuleByName(), if(), LoadPlantRulesWithOverrides(), foreach(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, AcceptVisitor(), if(), Create(), Perpetuum.Containers

### Community 612 - "Entity (Community 612)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, if(), foreach(), AddSetThresholdViewModel(), MatchesFilter(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels

### Community 613 - "Entity (Community 613)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), Command(), CheckArguments(), foreach(), ToString(), Perpetuum

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException(), Undock, Perpetuum.RequestHandlers

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), switch(), Open.Nat, Equals(), IsExpired(), GetHashCode(), ShoundRenew()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common, ConvertBack()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), foreach(), MineralScanResultMove

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Prepare(), GetValue(), Perpetuum.Data, Commit(), Transactional, SetValue(), Rollback()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), LogsToDictionary(), and(), ClearLog(), in(), ContainerLogEntry, Perpetuum.Containers

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, NotImplementedException(), Get(), CachedReadOnlyRepository(), GetAll(), Remove()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, GameTimeInfo(), FromCurrentTime(), FromTime(), if(), GetDayState()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), Perpetuum.AdminTool.NewItem, AddResearchCost(), AddTechTreeRow(), AddEnablerExtension(), Initialize(), LoadFromClone()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), SelectRandomDirection(), RandomMovement(), if(), Perpetuum.Zones.Movements, Start()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), ProduceDirection(), SimpleTileTerraformingOperation(), return()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, if(), BlurTerraformingOperation(), foreach(), AcceptVisitor(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, HandleRequest(), foreach(), FittingPresetApply(), using(), if(), Perpetuum.RequestHandlers.FittingPreset

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, UpdateLoop(), while(), Start(), AddProcess(), Perpetuum.Threading.Process, RemoveProcess(), Stop()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Sparks, SparkSetDefault()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), MissionHandler(), if(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), foreach()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), Save(), Perpetuum.AdminTool.ViewModels, Load(), RemoveSelected(), TranslationsViewModel()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, catch(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh(), var(), TotalIn()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, EntitiesModule, Load(), InitItems(), foreach(), NamedParameter(), Perpetuum.Bootstrapper.Modules

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), return(), Perpetuum, default(), for(), action(), IsNullOrEmpty()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnSaveClick(), OnAddClick(), OnReloadClick(), InitializeComponent(), while(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitMobileTeleport(), VisitTeleport(), TeleportUse(), TeleportPlayerValidator(), switch(), if(), ValidatePlayer()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, LoadOrThrow(), foreach(), ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, foreach(), if(), HandleRequest(), ExtensionRevert, using(), Perpetuum.RequestHandlers.Extensions

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Delete(), Insert(), Get(), CreateVolunteerCEOFromRecord(), Update(), NotImplementedException(), Perpetuum.Groups.Corporations

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), TakeOverCeoRole(), GetVolunteer(), AddVolunteer(), ClearVolunteer(), catch(), Perpetuum.Groups.Corporations

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), if(), HandleRequest(), PerpetuumException()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, if(), CreateWithRandom(), _action(), Update(), TimerAction(), Perpetuum.Timers

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Update(), WriteSessionCountToDb(), Stop(), Start(), SessionCountWriter(), Perpetuum.Services.Sessions

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), AppendTopScoresToPacket(), OnModuleUse()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), CalculateMaterialAndTimeEfficiency(), EndResearch(), CalculateFinalResearchTimeSeconds(), PerpetuumException(), return(), LoadItemAndResearchKit()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetServerPosition(), DecorDescription, GetHomogeneousPosition(), FindQuaternionRotation(), FindQuaternionRotationAndMirror(), Perpetuum.Zones.Decors, ToDictionary()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, foreach(), Compute(), EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckFieldTerminalRange(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), if(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, OnOkClick()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), Add(), GetByAccount(), GetByCharacter(), if(), SessionManager(), Stop()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), HandleRequest(), for(), using(), ZonePlaceWall, Perpetuum.RequestHandlers.Zone

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationVolunteerForCeo(), PerpetuumException()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, MatchesFilter(), foreach(), if(), AddAutoMarketItemViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, OpenSettings(), LoginAsync(), Cancel(), LoginViewModel()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules, SetupEffect(), MineDetectorModule()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, TargetBlinderModule(), SetupEffect(), if(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Add(), Delete(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, NpcSafeSpawnPointsRepository()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ChannelMember(), ToDictionary(), Perpetuum.Services.Channels, HasRole(), ToString()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, Perpetuum.RequestHandlers.Gangs, if(), GangKick(), HandleRequest(), using(), PerpetuumException()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), EffectEventHandler(), ApplyTo(), AppendToStream(), EffectFactory(), Update(), Perpetuum.Zones.Effects

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), Stop(), Start(), catch(), foreach(), Perpetuum.Accounting, using()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, DisplayException(), catch(), foreach(), if()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), if()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, CollectCoreConsumption(), OnPropertyChanged(), OnApplyEffect(), foreach(), GetTargetUnits(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), if(), AcceptVisitor(), DoHarvesting(), Perpetuum.Modules, OnAction()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), StackItems, Perpetuum.RequestHandlers.Zone.Containers

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootRow(), ApplySnapshot(), CreateNew(), NpcLootSnapshot

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), Perpetuum.RequestHandlers.Trades, TradeSetOffer(), lock()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent(), if(), AddSetMemberWindow()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), ApplySetEffect(), foreach(), Update(), Perpetuum.Robots.EquipmentSets, SetBonusEffectApplicator

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), CreateTMCoin(), Perpetuum.Services.ItemShop, CreateASICoin(), if(), AddInfoToDictionary(), RemoveFromContainer()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, GetHashCode(), ExtensionBonus(), Equals(), if(), ToDictionary()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, if(), CreatePresenceConfigurationFromRecord(), Get(), GetAll(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpot(), MissionSpotStat(), GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), foreach(), if()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), LootItem(), AppendToPacket(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): Robot.cs, if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), StopAllModules(), ResetTimer(), InitComponents()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, IMineralNodeRepository, GetAll(), Delete(), Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), FlushCache(), Perpetuum.Groups.Corporations, Get(), LoadCorporateInfo(), GetAnyInfoDictionary()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), RemoveFriend(), Perpetuum.Services.Social, GetFriends(), foreach(), GetFriendSocialState(), ToDictionary()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, MineralScanResultDelete, HandleRequest(), if(), foreach(), using(), Perpetuum.RequestHandlers

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, if(), Execute(), GenerateMineralNode(), VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, using(), ZoneDecorDelete, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationRentHangar(), using()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationVoteCast, using(), PerpetuumException()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), Perpetuum.RequestHandlers.Gangs, GangLeave(), HandleRequest(), if(), PerpetuumException()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, AcceptVisitor(), LotteryItem(), if(), WeightInfo(), PickRandomItem(), Perpetuum.Items

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Perpetuum.Items.Templates, RobotTemplateReader, GetAll(), Get(), CreateRobotTemplateFromRecord(), if()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Remove(), Update(), IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithFalloff(), WithExplosionRadius(), WithAttacker(), WithDamage(), if()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, if(), foreach(), HandleRequest(), using(), Perpetuum.RequestHandlers.Markets, MarketInsertAverageForCF()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SetupEffect(), SupportRemoteControllerModule(), if(), CreateAndConfigureRcu(), AddProperty(), Perpetuum.Modules

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetDestinationZones(), foreach(), GetAll(), Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap, MobileTeleportZoneMapCache()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), using(), foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), Perpetuum.Zones.Scanning.Scanners

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), SetArea(), Perpetuum.Zones.Terrains, ILayer, GetArea(), GetValue()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), if(), GetNextState(), IsBlocking(), Perpetuum.Zones.Terrains.Materials.Plants, PlantPhase

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, ItemShopBuy, if(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, using(), MarketBuyItem(), if(), ActivityEvent(), HandleRequest()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), SetComponentsFromRunningTargets(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), ToDictionary(), SetTargetDefinition()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Load(), foreach(), GetCommands(), Perpetuum.Bootstrapper.Modules, CommandsModule

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Perpetuum.Network, Disconnect(), TcpConnectionEventHandler(), Receive(), Send()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), TargetPoorestTile(), IndustrialTargetSelectionStrategy(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryInvokeStrategy(), TargetRichestTile()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), GetAll(), catch(), CreateUnit(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, OnAction(), if(), AcceptVisitor(), DoExtractMinerals(), RemoteControlledDrillerModule(), Perpetuum.Modules

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), Perpetuum.RequestHandlers.Gangs, if(), GangSetLeader(), HandleRequest(), PerpetuumException()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), ConnectionSettingsViewModel(), Save(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels, var()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using(), ZonePutPlant, PerpetuumException()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, CharacterExtensions(), if(), Clear(), Get(), Remove()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), FlockRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc, FlockSnapshot

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceSnapshot, Perpetuum.AdminTool.Npc, ApplySnapshot(), CreateNew(), PresenceRow()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, return(), NpcsModule, if(), Load(), switch(), Perpetuum.Bootstrapper.Modules

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), if(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Update(), Stop(), Perpetuum.Threading.Process, Create(), AnonymousProcess(), Start()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, OnPresenceExpired(), Factory(), LoadAll(), GetPresences(), _presenceFactory(), Update(), Perpetuum.Zones.NpcSystem.Presences

### Community 621 - "Entity (Community 621)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), AcceptVisitor(), AddItem(), Perpetuum.Containers

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketOrdersViewModel(), OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), Translate(), RefreshAsync()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, SubAmount(), Perpetuum.Common, AddAmount(), CentralBank, ICentralBank, Update()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, if(), GetByName(), AcceptVisitor(), SystemContainer(), return(), Perpetuum.Containers.SystemContainers

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, IsItemTrashed(), MoveToTrash(), Get(), Trashcan, Perpetuum.Containers.SystemContainers, return()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), Perpetuum.AdminTool.Templates, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), AcceptVisitor(), Equals(), ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnSpawned(), Log(), IRoamingPresence

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLogFormatter, LogMessage(), ChatLoggerFactory(), ChatLogEvent(), Format(), Perpetuum.Common.Loggers

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnCommited(), OnBalanceUpdating(), GetBalance(), CorporationWallet(), SetBalance(), Perpetuum.Groups.Corporations

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), ILockVisitor, LockVisitor, Perpetuum.Zones.Locking, VisitLock()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), Perpetuum.RequestHandlers, catch(), foreach(), DockAll(), HandleRequest()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceRepository(), Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadZoneSpawnPicksAsync(), PresenceLoad

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetRobotComponentExtensionBonus()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Perpetuum.Collections, Enqueue(), if(), while(), PriorityQueue(), TryDequeue()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), CreateFromRecord()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), Describe(), Entry(), CategoryFlagsCatalog(), foreach(), Perpetuum.AdminTool.Entities

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), catch(), foreach(), DeletePortMapAsync(), CreatePortMapAsync(), RenewMapping(), RenewMappings()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), LoadPricesAsync(), LoadConfigAsync(), Perpetuum.AdminTool.Economy, EconomyInsuranceRepository(), while()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, KillingBlowEventArgs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToString(), Update(), GetRespawnTime(), GetNextSpawnTime(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, ToDictionary()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Update(), Reset(), Perpetuum.Timers, Extend(), TimeTracker()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, CalculateSlope(), if(), OnAltitudeAreaUpdated(), OnAltitudeUpdated(), SetValue(), return(), Perpetuum.Zones.Terrains

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), CanUseAndCheckError(), MissionSwitch()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, if(), EnqueueProgressInfo(), DeliveryHelper(), AddKeys(), Factory()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), foreach(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, TakeDamage(), CalculateKersValue(), CalculateAbsorbedDamage()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, GetNextPresence(), GetAllActivePresences(), GetActivePresence(), INpcPresences, HasActivePresence()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SignInInfo(), LoginQueueService(), lock(), DequeueAccountInfo(), if(), SendQueueInfoToWaitingClients()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Update(), Start(), InterzonePresenceManager(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, if(), OnUpdate(), OutpostDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, DoDecay()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAny(), switch(), IsAdminOrGm(), Perpetuum, IsAnyPrivilegeSet(), return()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), Perpetuum.Zones.NpcSystem, OnUnitEffectChanged(), AcceptVisitor(), OnEnterZone(), AddLock(), OnUnitTileChanged()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), Perpetuum.Services.Insurance, PayOut(), InsuranceDescription, InsurancePayOut(), if()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterSelfDestructAI(), ToHunterApproachAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), NpcLootView(), OnAddClick(), OnSaveClick()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddAutoMarketItemWindow(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), while(), MatchesAnyRoot(), CategoryFlagsMask(), GetTierLabel(), BuildFilteredList(), Perpetuum.AdminTool.Packages

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), using(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, using(), PerpetuumException(), HandleRequest(), MixValues(), Perpetuum.RequestHandlers.Zone, RampSample

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), RobotInventory, AddItem(), AcceptVisitor(), Perpetuum.Robots, ReloadItems(), RelocateItem()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, GetInfos(), GetGenerators(), Generate(), Perpetuum.Services.Looting, ISplittableLootGenerator, ILootGenerator

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), PerpetuumException(), if(), HandleRequest(), GangSetRole(), Perpetuum.RequestHandlers.Gangs

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessEnquedAreas(), ProcessStuff(), Init(), if(), foreach(), for(), PBSHighwayHandler()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, RefreshAsync(), OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), foreach(), catch(), CanRefresh(), Perpetuum.AdminTool.ViewModels

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangDelete(), PerpetuumException()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), CharacterProfileRepository, GetAll(), Get(), CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), AddProperty(), EnergyDispersionEventArgs(), EnergyDispersionModule(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), TechTreeDonate(), Perpetuum.RequestHandlers.TechTree, if(), HandleRequest(), foreach()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), Factory(), DoTeleportAsync(), catch(), Perpetuum.Zones.Teleporting.Strategies, if()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), TeleportDescription, IsValid(), if(), GetRandomTargetPosition(), Perpetuum.Zones.Teleporting

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), if(), Perpetuum.Items, RespecToken, PerpetuumException()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Perpetuum, Min(), Max(), Average(), DivideTicks(), Divide()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), if(), Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitTeleport(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), VisitMobileTeleport()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, Perpetuum, using(), action(), if(), for()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, IntIDGenerator(), CreateIntIDGenerator(), CreateLongIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), foreach(), ToCharacter(), Perpetuum.Accounting.Characters, if()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, PopRelic(), SetAlive(), if(), ArenaRelic

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository(), Delete(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), Update()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), DefaultZoneUnitReader(), foreach(), if()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, CorporationSearch, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), if()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetStandingLimit

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), CompositeArtifactGenerator(), foreach(), AddGenerator()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, IZoneEffectHandler, RemoveEffect(), AddEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, if(), using(), MissionReset(), HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, OnModuleDefinitionChanged(), CategoryFlagsMask(), RobotTemplateSlotViewModel(), while(), PopulateModulePicks()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, TerrainLock(), if(), Equals(), AcceptVisitor()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, NewTemplateWindow(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, CopyToClipboard(), ExportScriptViewModel(), SaveAs(), Perpetuum.AdminTool.Export, if()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceManager, CreatePresence(), AddPresence(), GetPresences()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), if(), MissionResolveInfo, Perpetuum.Services.MissionEngine.Missions, FromRecord()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), ProfitingOwnerSelector, GetProfitingOwner(), if(), Perpetuum.Services.MarketEngine

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Add(), Perpetuum.AdminTool.Editing, ChangeQueue, Clear()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), KioskInfo

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), AwardPseudoThreats(), AddOrRefreshExisting(), if()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), MissionTargetInProgress(), WriteSuccessLog(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), if()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), using(), SocialBlockFriend, if(), Perpetuum.RequestHandlers.Socials

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, if(), PerpetuumException(), SignInSteam(), Perpetuum.RequestHandlers, LoadAccount()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionRemoveFacility()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), Create(), CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), Perpetuum.Services.Trading, ITradeService, AddTrade(), ClearTrade()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactInfo(), IArtifactReader, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactLoots()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Update(), Perpetuum.Threading, while(), if(), fixed()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), ZoneGetZoneObjectDebugInfo(), PerpetuumException()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, Perpetuum.RequestHandlers.TechTree, using(), HandleRequest(), foreach()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), using(), ZoneSetReinforceCounter, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor(), ProduceDirection()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, CharacterCheckNick(), catch(), HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Build(), WithStrategy()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, AttributeFlagsPickerWindow(), OnCancelClick(), InitializeComponent()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, OnLoaded(), if(), EconomyInsuranceView(), InitializeComponent()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), NpcReinforcementSpawner(), UpdateAggro(), CleanupAllAttackers(), if(), foreach()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), ToDictionary(), foreach(), if(), Perpetuum.Zones.Teleporting

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), SetTargetZone(), SetTargetTeleport(), SetSourceZone(), SetSourceTeleport(), TeleportDescriptionBuilder()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), GetGroupInfos(), TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Clear(), Remove(), Contains()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository, Insert(), GetAll(), UpdateActive(), Perpetuum.Zones.Teleporting

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, GetAllByCharacter(), DeleteFromDb(), InsertToDb(), Perpetuum.Groups.Corporations.Applications, Convert(), Converter

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionDeliver(), if()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), Perpetuum.Services.Looting, if(), AddMany(), AddWithStack()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Build(), WithStrategy()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): IState.cs, _onExit(), IState, Create(), Perpetuum.StateMachines, _onEnter(), _onUpdate()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), ToDictionary(), if(), CorporationDocumentConfig(), DeleteAllRegistered(), CorporationDocument()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), ReloadAsync(), foreach(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), catch(), if(), foreach(), RefreshFilter(), RebuildPickItems()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), SetFlag(), HasFlag(), EntityAttributeFlags(), Perpetuum.ExportedTypes

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), HighScoreService, GetHighScores(), Perpetuum.Services.HighScores, GetCharacterHighScores(), where()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, foreach(), ChannelCreateForTerminals(), HandleRequest(), if()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), ArmorRepairModule(), AcceptVisitor(), AddProperty(), ArmorRepairerBaseModule(), Perpetuum.Modules

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), OnFirstLoaded(), Perpetuum.AdminTool.Views, InitializeComponent(), await()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AddProperty(), OnError(), OnAction(), ModifyValueByReactorRadiation(), AcceptVisitor(), Perpetuum.Modules

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), AddProperty(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect(), AcceptVisitor()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), if(), Perpetuum.RequestHandlers.Zone, ZoneCleanBlockingByDefinition(), HandleRequest()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, for(), DirectPresence(), LoadFlocks(), CreateFlockConfigurationBuilder()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), HandleRequest(), FieldTerminalInfo, PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), PackagesView(), InitializeComponent(), Perpetuum.AdminTool.Views, if()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LineOfSight(), CylinderIntersection(), for(), GetAltitude(), Perpetuum.Zones, LOSResult

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, using(), if(), ExtensionBuyEpBoost(), HandleRequest()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, AccountUnban(), if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), Perpetuum.RequestHandlers, PerpetuumException(), if(), HandleRequest()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, Perpetuum.RequestHandlers.Characters, if(), PerpetuumException(), HandleRequest(), CharacterRename()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), PublishMessage(), if(), lock(), EventListenerService(), catch()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Add(), Perpetuum.Timers, foreach(), Update(), TimerList

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), if(), OnTick(), Perpetuum.Zones.Effects, CoTEffect

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, ArmorHardenerModule, if(), AcceptVisitor(), SetupEffect()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), RiftSpawnPositionFinder(), while(), Perpetuum.Services.RiftSystem, if(), OnRiftRemovedFromZone()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, BuildCommand(), if(), Perpetuum.Groups.Corporations, values(), CorporationTransactionLogger

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), PBSSetTerritoryVisibility, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), if(), BodyPullThreatHelper(), ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), GangRepository(), PerpetuumException(), if(), NotImplementedException(), InsertMember()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Insert(), Get(), GetAll(), CharacterFittingPresetRepository()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, foreach(), Perpetuum.RequestHandlers.Missions, MissionFlush(), HandleRequest(), using()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), Perpetuum.Zones, GetPlayerOrThrow(), GetCharacters(), GetPlayer(), SendMessageToPlayers()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), HostStateService, catch(), Perpetuum.Host, OnStateChanged()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), Perpetuum.Groups.Gangs, GetInvite(), RemoveInvitesByGang(), if()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), OnSpawning(), DoBeams(), DoSpawning(), if(), CheckReinforcements()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, InDoubt(), Commit(), Perpetuum.Data, Prepare(), _onCommit(), Rollback()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), foreach(), if(), ItemPacker, Perpetuum.Items, Pack()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onError(), _onCompleted(), Perpetuum.Reactive, AnonymousObserver(), _onNext()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), CachedTechTreeService(), GetUnlockedNodes(), AddInfoToDictionary()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, ProximityProbeRemove, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnNameChanged(), OnItemCountChanged(), OnPropertyChanged()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), if(), Perpetuum.Zones.Scanning.Ammos, IntrusionScannerAmmo(), AcceptVisitor()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, HandleRequest(), using(), if(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, CorporationDocumentOpen, if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), SetAlive(), incrementLifeSpan(), PopRelic(), if(), using()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, ProximityProbe, Perpetuum.Zones.ProximityProbes, AcceptVisitor(), OnUnitsFound(), GetNoticedUnits(), UpdatePlayerVisibility()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Heuristic(), Perpetuum.PathFinders, Calculate(), _calculator()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, PBSActiveObjectAction(), FeedWithItems(), GetDebugInfo(), CoreFromEnergyWell(), Perpetuum.Zones.PBS.Reactors, ToDictionary()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), SettingsLoader(), Perpetuum.Common, if(), foreach()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetAllActivePresences(), GetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, HasActivePresence(), if()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetDefenseThreshold, HandleRequest()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), foreach(), CharacterGetProfiles()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), BuildCommand(), PerpetuumException(), Perpetuum.Common.Loggers, Log()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), UnlockSpark(), SetSparkState(), if(), SparkHelper()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, HandleRequest()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, ToDictionary(), if(), for(), Perpetuum.Services.Relay

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Message(), Parse(), ToString(), Perpetuum

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcSetSafeSpawnPoint, using()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ScoringModeOption(), foreach(), ActivityTypeOption(), if(), OnPropertyChanged()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), MoveLayerFile(), ReadLayerAsByteArray(), Perpetuum.IO, CreateLayerPath()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), GenerateLoot(), ArtifactLootItems(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Perpetuum.Items, Activate(), AddProperty(), ServerWideEpBooster, Initialize()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), SeasonDetailView(), while(), OnBackClick(), Perpetuum.AdminTool.Views

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Open.Nat.Discovery, Search(), Receive(), AnalyseReceivedResponse(), ISearcher

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), Perpetuum.AdminTool.Views, OnCancelClick(), NewEntityWindow(), InitializeComponent()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), if(), WithDuration(), WithTargetPosition(), WithSourcePosition(), WithPosition()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Get(), return(), Perpetuum.Zones, GetNameByZoneId(), ZoneStorage

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, foreach(), switch(), Perpetuum.RequestHandlers, HandleRequest(), TryGetRobotFromZone(), using()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), IEquipmentSetRepository, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, HandleRequest(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production, if(), using()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddNpcLootRowWindow(), InitializeComponent(), OnCancelClick()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAllByPresence(), GetAll(), if(), FlockConfigurationRepository(), cast(), Delete()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), if(), HandleRequest(), IntrusionSAPGetItemInfo

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), SelectRandomFlockByPresence(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, foreach()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), RespawnAllDeadNpcs(), CreateMemberInZone(), Log(), ModifyRespawnMultiplier(), if()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), GetWorldTargets(), foreach(), if(), Perpetuum.Zones.Teleporting

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), OnFilterChanged(), MatchesFilter(), CategoryFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Refresh(), SeasonStatisticsViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), GetCalibrationDefaults()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), OnPropertyChanged(), NewSeason(), LoadAsync(), catch(), ShowPackagesPanel()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): LandMine.cs, UpdateVisibility(), GetThis(), CheckDeploymentAndThrow(), if(), IsDetected(), OnDead()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), Perpetuum.Log, DebugInfo(), DebugWarning(), Logger(), Exception()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Exit(), Update(), ToRetreatCombatDroneAI(), UpdateHostile(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, GetBossInfoByFlockID(), if(), CreateBossInfoFromDB(), NpcBossInfoBuilder()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), MarketGetDefinitionAveragePrice(), Perpetuum.RequestHandlers.Markets, HandleRequest(), if()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, foreach(), MarketGetInfo, catch(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), if(), HandleRequest(), AccountDelete(), Perpetuum.RequestHandlers.AdminTools

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Stop(), Perpetuum.Threading.Process, IProcess, Start()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), InitializeComponent(), if(), LoginWindow()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackersRepository

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), foreach(), ForceFactionStandings(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangInvite()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct(), GetByTargetDefinition(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, SendMailStatusAsync(), if(), OnFirst(), using(), BuildStatusMessage(), ExpiringPBSDockingBase()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionStart(), if(), using()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), SetHomeRange(), Perpetuum.Zones.NpcSystem.Flocks, action(), FromDictionary(), Factory()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddTemplateRelationRowWindow(), InitializeComponent(), OnCancelClick()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, AnonymousDisposable(), Create(), if(), Dispose()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers, PollAnswer

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), foreach(), Perpetuum.Items, ItemRepairer, Visit()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), CanApplyEffect(), OnApplyingEffect(), OnError()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, InitializeComponent(), if(), AutoMarketView(), OnFirstLoaded(), Perpetuum.AdminTool.Views

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), ToHunterPatrolAI(), Update(), ToHunterSelfDestructAI(), Enter()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, FillModuleActivators(), ToAggressorAI(), ToHomeAI(), Enter(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnTakeOver(), OnDamageTaken(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), foreach(), IncrementNpcScore()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), UnicastAddresses(), Open.Nat.Utils, GatewayAddresses(), IIPAddressesProvider

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnTick(), OnRemoved(), if(), InvulnerableEffect, Perpetuum.Zones.Effects

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetMaxRegisteredCount(), GetRegisteredCharacters(), CharactersRegisterHelper(), Perpetuum.Zones.PBS, ReloadRegistration()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), ForceDockAdmin(), HandleRequest(), Perpetuum.RequestHandlers, ForceDock

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, DoHarvesting(), if(), LargeHarvesterModule(), catch(), CreateBeam()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), AddProperty(), if(), ApplyRobotPropertyModifiers(), foreach(), Module()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), foreach(), ZoneDrawBlockingByDefinition()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), Get(), IAccountRepository, GetBySteamId(), Perpetuum.Accounting

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnConfirmClick(), InitializeComponent(), OnCancelClick(), ConfirmSqlWindow()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), CheckInactivePlayers(), CheckPlayersInRange(), if(), PassiveHackingSAP(), foreach()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), AddKeyWindow(), InitializeComponent(), OnAddClick()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Perpetuum.EntityFramework, Position(), return(), ToGenxyString(), EntityDefaultOptions()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), GenerateRandomPointsOnly()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, if(), TryCreate(), Perpetuum, RegisterCreator()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), MarketFlush()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), using(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetSave()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), FittingPresetDelete, HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToGuardCombatDroneAI(), ToRetreatCombatDroneAI()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, return(), ToString(), IsBetween(), GetHashCode(), FromDelta()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, for(), ClearPlantBlocking(), DamageToPlantOnArea(), IsPassable(), IsBlocked(), if()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), HandleRequest(), Perpetuum.RequestHandlers, if(), BaseListFacilities()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), AppSettingsStore, Perpetuum.AdminTool.Settings, Load(), Save()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, HandleRequest(), using(), ProximityProbeRegisterSet(), if(), Perpetuum.RequestHandlers

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Identifier(), Of(), OfNullableInt(), Perpetuum.AdminTool.Editing, OfNullableLong()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnPresenceExpired(), if(), foreach(), OnSpawned()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, for(), CreateTerrainDataFilename(), if(), foreach(), LayerFileIO(), while()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), ConvertBack(), EnumIntConverter, Perpetuum.AdminTool.Common, if()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, ILootService, GetIntrusionLootInfos(), GetFlockLootInfos(), GetNpcLootInfos()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), SetActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, IsActivePresence()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), Contains(), IIndustrialValueManager, Remove()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), HandleRequest(), if(), AccountGet(), Perpetuum.RequestHandlers.AdminTools

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), if(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), foreach()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Socials

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnReloadClick(), OnCloseClick(), InitializeComponent(), PresenceFlocksWindow(), Perpetuum.AdminTool.Views

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), Subscribe(), Update(), Perpetuum.Services.Daytime, if(), OnSubscribe()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitGravelLayer(), CompareTo(), VisitLiquidLayer(), VisitOreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, catch(), foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, foreach(), HandleRequest(), CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations, using()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), EnergyStateFactory(), ActiveEnergyState(), if(), foreach(), PBSArmorRepairerNode()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Perpetuum.Zones.Terrains.Terraforming, AcceptVisitor(), DoTerraform(), TerrainDegradeOperation(), Prepare()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), Perpetuum.RequestHandlers, if(), using(), HandleRequest()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, ChannelManager(), UpdateChannel(), LeaveChannel(), if(), foreach(), DiscordIntegrationMessage()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneForceDeconstruct

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, PerpetuumException(), ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, NodeUnlocked(), Perpetuum.Services.TechTree, ITechTreeService, AddInfoToDictionary(), GetUnlockedNodes()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), GetDefinitionConfigUnits(), Perpetuum.RequestHandlers, GetDefinitionConfigDict(), return()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), for(), Init(), ToDictionary(), Perpetuum.Services.ProductionEngine, Factory()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), foreach(), if(), ExecuteHelper(), SetParameter(), Execute()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), OnActivityTypeChanged(), OnSelectedEquipmentSetChanged(), InitializeMaterialLists()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, GetAll(), if(), CheckStanding(), ItemShop(), PerpetuumException(), UpdateGlobalPurchaseCount()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), GetFinishedAndLastMissions(), TriggeredMissionStart(), SelectAndStartRandomMission(), PerpetuumException(), SelectAndStartConfigMission()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), IHighScoreService, UpdateHighScore()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), ProductionInProgressCorporation(), if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), HandleRequest(), LoadCwData(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, return(), GetAllPublicDockingBases(), if(), UnitHelper(), CreateUnit(), DockingBaseHelper()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), Perpetuum.Modules.Weapons, CheckAccuracy(), AddProperty(), FirearmWeaponModule()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitRepository, Insert()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), if(), PBSSetReimburseInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, while(), EnqueueMiningLog(), Update(), MiningLogEntry, Perpetuum.Zones, Factory()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetAllByDockingBase(), GetCommon(), GetAllByCharacter()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdminCommand(), CommandDelegate(), IsAdmin(), commandMethod(), Perpetuum.Services.Channels.ChatCommands, TryParseAdminCommand()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), if(), DistanceConstants

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, if(), HasValue(), TranslationRow, OnPropertyChanged(), Perpetuum.AdminTool.Translations

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), StealthModule(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), AcceptVisitor(), OnError(), OnAction(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, return(), HandleRequest(), GetMyKillReports, switch()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarSetAccess, if(), using(), HandleRequest()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, return(), ExecuteTerraforming(), if(), DisplaySlopesFromBuffer(), FillBufferWithCurrentAltitude(), CalculateBufferOffset()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckCombatState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckContainerType()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, catch(), Discover(), Exception(), if(), foreach(), UpnpSearcher()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, EnqueueHarvestLog(), while(), HarvestLogEntry, Factory(), Perpetuum.Zones, Update()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if(), using()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), if(), Perpetuum.Modules, OnGathererMaterial(), CalculateEp()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, UpdateAllProperties(), ShieldHardenerModule(), CreateEffect(), GetProperties()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Perpetuum.Zones.Effects, Arm(), if(), IsArmed(), Detonate()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, OnAction(), if(), NeuralyzerModule(), foreach()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, CreateAndConfigureRcu(), HunterRemoteControllerModule(), SetupEffect(), Perpetuum.Modules, AddProperty()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, for(), if(), ZoneRestoreOriginalGamma

### Community 841 - "Entity (Community 841)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, ContainsKey(), CopyTo(), Contains(), Clear(), TryGetValue()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), GangInviteInfo(), ForceRemove(), Perpetuum.Groups.Gangs, Update()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), if(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TakeTransportAssignment()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterDelete(), using()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveResearchCost(), if(), HasDuplicatePointTypes(), RemoveEnablerExtension(), RemoveTechTreeRow(), foreach()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), PerpetuumException(), Check(), Perpetuum, Argument()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), ZoneItemShopList

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, OutpostPrototyper, OutpostMill, OutpostRefinery, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, if(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarPayRent

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo(), AcceptVisitor(), Kiosk()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetBaseEid(), CreateCollector(), IsVisible(), Perpetuum.Services.MarketEngine, InsertAveragePrice(), GetAveragePriceByMarket()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, AddInvite(), GetInvites(), Perpetuum.Groups.Gangs, RemoveInvite()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), AccountBan(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), if(), HandleRequest(), AccountConfirmEmail(), Perpetuum.RequestHandlers

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), CorporationInviteReply(), using(), Perpetuum.RequestHandlers.Corporations, if()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), Generate(), CompositeLootGenerator(), foreach()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): Trade.cs, Factory(), Perpetuum.Services.Trading, GetItems(), TransferItems(), SendFinishCommand(), SetOffer()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, return(), InsuraceFacility(), GetInsurancePrice(), if(), InsuranceBuy(), foreach()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), FindMyStructure(), for(), ReadMissionInProgressByRecord(), switch(), if()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Factory(), GetDefaultPrice(), GetAverageWorldPriceByComponents(), LoadPrices(), Perpetuum.Items, GetAveragePrice()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, if(), CoreBoosterModule(), ConsumeAmmo(), OnAction(), Perpetuum.Modules

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), ListEnvironmentDescriptions(), Perpetuum.Zones.Environments, IEnvironmentHandler, CollectEnvironmentFromPosition()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), foreach(), Perpetuum.Groups.Gangs, OnGangDisbanded(), GetInvites(), Stop()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), HandleRequest(), Perpetuum.RequestHandlers.Production, if(), using()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), foreach(), catch(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), return(), PBSEnergyWell(), SaveToDb(), foreach()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), Perpetuum.Items.Templates, GetAll(), Init()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), ReturnToHomePosition(), Exit(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailDelete, using()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), Perpetuum.RequestHandlers.Mails, MailMoveToFolder, HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionTest()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), CachedTechTreeInfoService(), GetNodes(), Perpetuum.Services.TechTree

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), Update(), if(), Perpetuum.Services.Relay

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer, switch()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), using(), MissionAbort()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, foreach(), UnitPropertiesUpdatePacketBuilder(), Build()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangInfo(), if()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate, if(), HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, OnStartup(), if(), Shutdown()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), SignOut

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingRewardRepository(), TrainingReward()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset, using()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), Layer(), OnUpdated(), OnAreaUpdated(), OnUpdating()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, Perpetuum.Services.Sparks, foreach(), GetAllBySparkID(), SparkExtensionsReader

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, ToString(), VolunteerCEO, ToDictionary()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), Perpetuum.RequestHandlers.Zone, Visit(), UseItemVisitor()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentGiveUp

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor(), Update()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet, using()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetName, using()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, AccountCreate()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), CalibrationProgramCapsule(), CalibrationCapsuleRecord(), Perpetuum.Items

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), if(), return(), for(), GetNames()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, GetCharacterSocial(), Perpetuum.Services.Social, if()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSampleEnvironment

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, Tag(), Perpetuum.Units, GetTagger()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, using(), ProductionResearch(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), ProductionSpawnCPRG, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), lock(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, WreckBeamBuilder(), GetWreckBeamType(), Build()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetAvatar, HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult(), FindClosestWalkable(), Find()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, using(), RequestInfiniteBox, HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), Perpetuum.RequestHandlers, RobotEmpty, HandleRequest()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), if(), Perpetuum.Zones.Beams, GetBeamByDefinition()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), IsAllNotIdle(), Update()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), RelicsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if(), GetIntrusionMySitesLog

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), using(), AddNews, Perpetuum.RequestHandlers

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, CorporationVoteStart, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionLineCalibrate()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), Perpetuum.Items.Templates, Create(), Build(), ToDictionary()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, GetWebResponse(), if(), SoapClient(), using(), InvokeAsync()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), Perpetuum.Items, GetHashCode(), ToString(), ToDictionary()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), INpcReinforcementsRepository

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), IN(), for(), Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), Perpetuum.Services.Social, FriendInfo(), ToDictionary()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), TileScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, Perpetuum.RequestHandlers, SendReimburseInfo(), HandleRequest()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, InitStateMachine(), WithinRangeOfNPCBase(), GrowingNPCBasePresence()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Log(), _logger(), Perpetuum.Log.Loggers

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), TransportAssignmentDeliver, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), if()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, Perpetuum.Services.Mail, if(), toDictionary()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), Perpetuum.Services.Weather, WeatherEventListener(), WeatherMonitor()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), HandleRequest(), Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), ZoneFillGroundTypeRandom

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), UndockSpawnPositionSelector, Visit(), Perpetuum.Units.DockingBases

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, Perpetuum.AdminTool.Settings, ConnectionSettings, BuildConnectionString(), if()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), Enter(), ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Update()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Perpetuum.Zones.NpcSystem.AI, ToActiveAI(), Enter(), TurretAI(), Update()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, AddProperty(), Perpetuum.Zones.RemoteControl, Initialize()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToEscortIndustrialDroneAI(), Update()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Update(), Enter(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus, HandleRequest()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Build(), while(), Perpetuum.Zones.Terrains, Generate(), IsPassable()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, foreach(), for(), while(), Perpetuum.Collections.Spatial, Query()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), foreach(), Perpetuum, IsNullOrEmpty()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), MaterialInfo, ItemInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), NullLootGenerator, Perpetuum.Services.Looting, GetInfos()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetMessage(), NpcMessage(), Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), Activate()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, ICharacterExtensions, Get(), Remove(), Perpetuum.Services.ExtensionService

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Perpetuum.Zones.Beams, Add(), Clear()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), HandleRequest(), RemoveMissionStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), Destination(), CustomRiftConfig(), CustomRiftConfigReader(), if()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainerOrThrow(), foreach(), ZoneExtensions, Perpetuum.Zones, FindContainer()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsGet, HandleRequest(), if()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), LootInfo(), Perpetuum.Items, Open()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationPayOut, using()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, Perpetuum.Services.Relay, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, WasExtensionPointsCheckToday(), Update()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), OnRequipUnit(), if(), ProcessDamage()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), Perpetuum.Zones.Artifacts, ToString()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), Perpetuum.Modules, TryGetMiningAmmoModifier(), ApplyMiningAmountModifier(), CalculateValue()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), Dock, using()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, OnUpdate(), PBSActiveObjectAction(), LazyInitCycleTime(), PBSActiveObject(), Perpetuum.Zones.PBS

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailSend

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), PollGet

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), Perpetuum.RequestHandlers, EnableSelfTeleport(), if()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), if(), OnOrderTypeFilterChanged(), foreach(), CanRefresh()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), GetRandomPosition(), GetCenter(), Perpetuum, Ground()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), GangCreate(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), GetNews

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, if(), AddProperty(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), GetTargetsByPosition()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, HandleRequest()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionAdminTake()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, DoTeleport()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateSessions(), foreach(), MeasureUpdate(), if(), UpdateUnits()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), RiftManager(), SpawnRift()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), ChangeModule(), using(), Perpetuum.RequestHandlers

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), if(), foreach(), ItemPriceHelper(), Visit()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), InitMedicine(), return(), WallHealerDeployer(), if()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, OnError(), AddProperty(), AcceptVisitor(), OnAction()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Perpetuum.Log.Loggers, ColoredConsoleLogger(), Log(), switch()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, Create(), AdminCommandData, CommandArgs()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), Dispose(), Init(), using(), if()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), using(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), HandleRequest(), GetZoneInfo(), Perpetuum.RequestHandlers

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, Create(), EntityFactory(), if()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetVisibleUnits(), GetThis(), CreateInfoDictionaryForProximityProbe(), UpdateVisibility(), if()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), catch(), Dispose(), PlayerMoveCheckQueue(), if()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), if(), ProcessCircleHardEdge(), UpdateControlInfoWithinRange(), for()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), MailDeleteFolder, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DoExtractMinerals(), CheckEnablerEffect(), if(), DrillerModule(), foreach()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, ToDictionary(), ForceConfirmEmail(), Account

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), AddProperty(), DetectionModule()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Multiply(), Threat(), ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), AcceptVisitor(), LimitedBoxContainer, Perpetuum.Containers

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), HandleMessage(), ValidateMessage(), TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSetParameter

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), IsPassed(), Perpetuum.Timers, GlobalTimer()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), Perpetuum, GetHashCode(), FromLength(), ToString()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), UpdateNews, Perpetuum.RequestHandlers, using()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Intrusion

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), CorporationBulletinEntryDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), if(), Visit()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), Scanner(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks, if()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), Activate(), GetTeleportDescriptions(), ToDictionary()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), AddInvite(), Start(), Update(), GangInviteService()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, OnValidate(), OnBuild(), CreateFromDictionary()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, Perpetuum.Services.Seasons, ISeasonService, OnCharacterLogin(), RecordActivity()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), FindSpawnPosition(), IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, fixed(), SetKeepAlive(), catch()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), while(), new(), AutoMarketRepository(), if()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), LoadAggregateInfos(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), TryGetWeatherMessage(), GetEffect(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRename(), using()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), Factory(), Perpetuum.Groups.Corporations, GetOrAddCorporation(), switch()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, if(), HandleRequest()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), OnAction(), Perpetuum.Modules.Terraforming, CreateBeam(), ConsumeAmmo()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), foreach(), Perpetuum.Robots, RobotSetup()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules, ScanItems(), ItemScannerModule()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IsHostile(), IndustrialTurret(), Kill(), if(), EjectCargo()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), Perpetuum.Containers, CheckDockedState(), IContainerAccessChecker, Create()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), BaseSelect

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Clear(), DateTimeOffset(), Perpetuum, HandleRemovedCacheItem(), foreach()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, if(), HandleRequest(), CharacterSetNote, Perpetuum.RequestHandlers.Characters

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, Create(), RemoteControlledTurretBehavior(), AggressiveBehavior(), switch()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, Convert(), ConvertBack(), Perpetuum.AdminTool.Common

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, ProductionHistory, Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), ExportScriptWindow(), InitializeComponent()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, IArtifactLoot, ArtifactLoot(), GetLootItemBuilder()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), ItemCountOnZone(), if(), Perpetuum.RequestHandlers

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), PseudoThreat(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), using(), MarketTaxChange, Perpetuum.RequestHandlers.Markets

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, ContainerLogger(), AddLogEntry(), foreach(), WriteLog(), if()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetRunsOnZone(), Visit_MissionTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionStructureTarget()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, if(), HandleRequest(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, while(), LoadAllAsync(), NpcLootRepository()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), AddReader(), CompositeArtifactReader(), Perpetuum.Zones.Artifacts.Repositories

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, DeleteArtifact(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), GetExtensionHistory(), ExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionReset

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentTransfer, using()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), Channel(), SendToAll(), GetMember(), SendToOne()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), StackSelection

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, LoadMaterials(), GetMaterialInfo(), MaterialHelper()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, return(), if(), foreach(), CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), HandleMessage(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, GetCredit(), Perpetuum.Accounting.Characters, SetCredit(), ICharacterCreditService

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverSingleMission(), GenerateDeliveryHelpers(), DeliverMissionByRequest()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), Perpetuum.Players, Packet(), ErrorPacketBuilder()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, Build(), builder(), AnonymousBuilder()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), RealMaxSlotsPerCharacter(), Reprocessor(), ReprocessQuery(), if()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), ToString(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationForceInfo, using()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates, if(), HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, LoadAllAsync(), FlockLoad, Perpetuum.AdminTool.Npc, LoadByPresenceAsync()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterIsOnline(), HandleRequest()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), Perpetuum.Services.Sessions, if(), int(), GetHashCode()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, ProductionCancel(), HandleRequest(), using()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), Init(), ProductionDecalibration(), ProductionComponent(), Perpetuum.Services.ProductionEngine

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, HandleRequest(), if()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, Load()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), CheckSlope(), for(), SlopeLayer(), UpdateSlopeByArea()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), PerpetuumException(), CreateDeployableItem(), Perpetuum.Deployers, if()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), ItemPropertyModifier(), if(), Modify(), Create()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, HandleRequest(), IRequestHandler, RequestHandlerProfiler(), Perpetuum.Host.Requests

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync(), LoadAllSetsAsync()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, if(), AcceptVisitor(), ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Perpetuum.Containers.SystemContainers, Create(), DefaultSystemContainer, return()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), SelectActiveRobot(), using(), Perpetuum.RequestHandlers

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterPatrolAI(), ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), foreach(), if(), CreatePresence(), AddPresence()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Channels, ChannelLeave()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, MineralScanResultUploadFromItem, HandleRequest(), using()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), NpcEgg, OnSummonSuccess(), Perpetuum.Zones.NpcSystem

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), if(), CalculateValue()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, GenerateTerritoryDictionary(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, _formater(), Format(), DelegateLogEventFormatter()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, if(), Delete(), Insert(), Update()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear, using()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, if(), foreach(), ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, OnDead(), DestructionSAP(), GetWinnerCorporationEid(), AppendTopScoresToPacket(), if()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), GiftOpen(), using(), Perpetuum.RequestHandlers

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, Init(), GetByPresence()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneDrawDecorEnvironment, HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, if(), CorporationMyStandings(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, EpForActivityDailyLog, Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList(), LoadExtensionCategories(), HandleRequest()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), CompareTo(), Node(), Perpetuum.Zones.NpcSystem.AI

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), RefreshAsync(), CanRefresh(), Perpetuum.AdminTool.ViewModels, AutoMarketStatisticsViewModel()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentSubmit

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), Perpetuum.Modules, AddProperty(), GangModule()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), ExtensionReader(), GetAllRaceExtensions()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), if(), CreateFromRecord(), PerpetuumException(), SparkTeleportRepository()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, GetAll(), Get(), CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteApplication

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate(), using()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), if(), RelicLootGenerator(), GetLootItemBuilder(), RelicLoot()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), Update(), Perpetuum.Services.RiftSystem.StrongholdRifts, if(), return()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), DefaultPropertyModifierReader, GetByDefinition(), Perpetuum.Items

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), ProductionUnrepairItem, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, StandingList(), HandleRequest(), if()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationCeoTakeOverStatus(), HandleRequest()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), DoRefresh(), Perpetuum.Services, ArtifactRefresher

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, ProductionLineDelete(), using(), HandleRequest()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Builder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), TransactionLogEvent

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneUploadScanResult()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), foreach(), PrintDebug(), GetLootItems(), if()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), Perpetuum.Deployers, AreaBombDeployer(), if()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), using(), ForceStanding(), Perpetuum.RequestHandlers.Standings

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), CheckResult(), GetRandomPos()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, MassMail, ToSimpleDictionary(), ToDetailedDictionary()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), ZoneManager, GetPlayer(), IZoneManager, Perpetuum.Zones

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), ItemUnpacker, Perpetuum.Items, Unpack()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), switch(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), Update(), Perpetuum.StateMachines, FiniteStateMachine

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), HandleRequest()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, using(), OnPBSStopFacility(), catch(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), GetRifts

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), DelegateConverter(), Perpetuum.Converters, _converter()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), CharacterSearch, Perpetuum.RequestHandlers.Characters

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), HandleRequest()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, if(), HandleRequest()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, MissionArtifactGenerator(), GenerateArtifacts(), if(), Perpetuum.Zones.Artifacts.Generators

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsTrue(), Open.Nat.Utils, IsInRange(), IsNotNull(), ArgumentNullException()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnConnectionCreated(), Init()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), if(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), while(), Perpetuum.Data, ToEnumerable()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), Perpetuum.Zones.Training, UseItem(), TrainingKillSwitch

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerAreaUpdated(), LayerUpdated(), Perpetuum.Zones.Terrains

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), using(), CorporationSetColor, Perpetuum.RequestHandlers.Corporations

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, catch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), CorporationDocumentUpdateBody, using(), Perpetuum.RequestHandlers.Corporations

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItemOrThrow(), if(), LoadItem(), PerpetuumException(), Perpetuum.Items.Helpers

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, StopProcess(), if(), catch(), foreach(), ProcessManager()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, ApplyBlobPenalty(), Perpetuum.Zones.Blobs, UpdateBlob()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), if(), foreach(), SetComponents(), RandomCalibrationProgram()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), AddEffectModifier(), CalculateValue(), IsRelated(), Perpetuum.Modules.ModuleProperties

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), CreateTargetItem(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CheckGlobalLimit()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), Perpetuum.Zones.Effects, EffectPacketBuilder(), if()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneKillNPlants

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate(), if(), HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, if(), foreach(), RebuildSlots(), LoadFromGenxy(), PopulatePicks()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, GoodiePackRedeem(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, if(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), CompositeLogger(), Log(), Perpetuum.Log.Loggers

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ExtensionInfo(), Perpetuum.Services.ExtensionService, ToDictionary()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), HandleRequest(), for(), Perpetuum.RequestHandlers

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp(), using()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete, HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, GetStanding(), GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetList

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, HandleRequest(), ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production, using()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, if(), Perpetuum.RequestHandlers.Corporations

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach(), HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), RegisteredPlayer(), AlarmSwitch(), foreach(), if()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, catch(), foreach(), if(), OnPropertyChanged(), TryAdd()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), Perpetuum.Zones.PBS, if(), PBSObjectSaver()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, GetStrongholdTargets(), StrongholdTeleportTargetHelper()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), GetMarketState()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), InverseBoolConverter, Convert()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadCategoryRowsAsync(), while(), Perpetuum.AdminTool.Economy, var(), LoadAutoMarketRowsAsync()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, catch(), CreateZoneEffectFromRecord(), GetStaticZoneEffects()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Start(), Stop(), Perpetuum.Threading.Process, if(), catch()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor, VisitLiquidLayer(), VisitGravelLayer()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, HandleRequest(), Perpetuum.RequestHandlers, while(), foreach(), using()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), OnFlockRemoved(), InterzonePresence(), InterzoneRoamingPresence(), if()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteChar(), WriteHexInteger(), for(), GenxyWriter(), if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), SetDecor(), catch(), if(), return()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, Size(), Perpetuum.Collections.Spatial, CalculateGridSize()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, BaseGetInfo(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), Perpetuum.RequestHandlers, TransferData(), HandleRequest()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, foreach(), AddSetMemberViewModel(), MatchesFilter()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), LogExceptions(), catch(), Perpetuum

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, foreach(), HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), Perpetuum.RequestHandlers.Zone, JumpAnywhere(), HandleRequest()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, InactiveAI(), Perpetuum.Zones.NpcSystem.AI, ToInactiveAI(), Enter()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), Perpetuum.RequestHandlers, SendReimburseInfo(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, LazyLookup(), GetEnumerator(), Contains()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), Perpetuum.Zones.Terrains, if()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, IUpdateableLayer, CopyFromStreamToArea(), CopyAreaToByteArray()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), if(), ActiveEnergyState(), EnergyStateFactory(), PBSFacilityUpgradeNode()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateList()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), TryInvokeCommand(), AdminCommandRouter(), if(), WriteLogToDb()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, GetOrThrow(), Container, GetContainersWithItems()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, if(), BuildCommand(), CharacterTransactionLogger

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts(), Artifact()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), if(), CanUse(), PerpetuumException(), switch()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), FlockConfigurationBuilder(), SetID(), Build(), With()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), using(), MissionStartFromZone(), Perpetuum.RequestHandlers.Zone

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetValue(), IAltitudeLayer, GetAltitude(), Perpetuum.Zones.Terrains

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RedeemableItemActivate()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), TrainingRewardBuilder(), Build(), Perpetuum.Zones.Training.Reward

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), HandleRequest(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), catch(), if(), Init(), using()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), CharacterCreditService, GetCredit()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneDecorLock

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), Perpetuum.Zones.Movements, Update(), NullMovement

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, if(), HandleRequest(), GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetMaterialLayer(), Perpetuum.Zones.Terrains, ITerrain, GetLayerByType()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), FieldEccmEffectGenerator(), GetTargetsByPosition(), ApplyFieldEffect(), AddProperty()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), HandleRequest(), RequestStarterRobot, Perpetuum.RequestHandlers

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRetrieve

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), OnError(), Dispose(), Observer, Perpetuum.Reactive

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), Wallet(), GetBalance(), Perpetuum.Wallets, OnCommited()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), ZoneSOS()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), if(), GetHashCode(), PBSConnection(), WriteLog()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnAction(), AcceptVisitor(), OnStateChanged(), CanApplyEffect()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), PlantRule(), CheckConsistency(), return(), GetBlockingHeight()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ItemResearchLevel

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), if(), Perpetuum.Host, Update()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), if(), DoSummon(), PBSEgg()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), using(), Perpetuum.Network

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig(), HandleRequest()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), LockHostile(), IsHostile(), if()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, if(), OnAction(), ConsumeAmmo()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, return(), BuildConstructionAmmoLoot(), if(), GetByLevel()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, TestOne(), catch(), for()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEnvironmentDescriptionList

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SpecimenProcessingSAP(), SendProgressToPlayer(), if()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Extension(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), OnPropertyChanging(), Clear(), Perpetuum.EntityFramework

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), Perpetuum.Zones.Terrains.Materials, ToMaterialType()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase, HandleRequest()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache, HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, RelayOpen(), HandleRequest()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), ILoggerCache, Perpetuum

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SystemInfo

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, ChannelBan(), HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), LongIDGenerator, Perpetuum.IDGenerators

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), CollectEnvironmentFromPosition(), ZoneEnvironmentHandler(), for()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), GetNext(), Perpetuum.Selectors

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), ContainerAccessChecker(), if(), CheckAccess()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, GetCommandByText(), Commands()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityInfo()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityDescription(), HandleRequest()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using(), foreach()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Log(), Perpetuum.Log.Loggers, Dispose(), BufferedLogger()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), while(), if(), NewItemRepository()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), if(), catch(), Perpetuum.RequestHandlers

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), foreach()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, CorporationMember, ToDictionary()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, GetArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Repositories, switch()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), GetUnitInfo(), Perpetuum.Zones.CombatLogs

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), if(), foreach(), TransferCredit()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString(), IndustrialValue()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), if(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), foreach(), DrawAllTargetsOnZone(), DrawEntriesOnBitmap()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), SendUpdateToOwner(), if(), CheckParentRobot()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, ToDictionary(), AccountTransactionLogEvent()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, ToDictionary(), Perpetuum.Accounting.Characters

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), NeutralBehavior(), RemoteControlledDroneBehavior(), Behavior()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), AddProperty(), CalculateValue(), Perpetuum.Zones.Scanning.Ammos

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), Init(), Perpetuum.Modules, GetModifiers()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, Visit(), IEntityVisitor

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), HandleRequest()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, EntityAttributeFlags(), RobotTemplateEditorEntity

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), HandleRequest_old()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), CharacterCorporationHistory

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), Build(), Perpetuum.AdminTool.NewRobot, StripPartRefKeys()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Perpetuum.Zones.Movements, Start(), Update(), foreach()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), MiningLogHandler(), WriteMiningLogToSql(), foreach()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), Perpetuum.Services.Sessions, DeselectCharacter()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor, HandleRequest()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), HighScore(), CreateHighScoreFromRecord(), if()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, EpForActivityLogger, BuildCommand()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Update(), Perpetuum.Services.Weather, getWeatherState()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), Perpetuum, return()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, foreach(), SetPauseInFacility(), NotifyClient(), if()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), OnIsLoadingChanged(), foreach(), if()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), WriteLog(), ReturnToHomePosition(), if()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, ProxyBuilder(), Build()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), ToString(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Perpetuum.Builders, Build()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), if(), foreach()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), MarketGetMyItems(), Perpetuum.RequestHandlers.Markets

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), DistortionMultiplier(), Perpetuum.Services.ProductionEngine

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), Get(), Perpetuum.Services.Sparks, CreateSparkFromRecord()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, CleanExpiredThreats(), lock(), PseudoThreatManager(), foreach()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterListNpcDeath

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache, HandleRequest()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, IRobotTemplateRepository, DeleteByID()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Add(), GetRandom(), WeightedCollection, Perpetuum.Collections

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), PbsModule

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCancelEnterQueue

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState, HandleRequest()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDeselect()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Update(), Stop(), Factory()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), if(), GetAll(), VolunteerCEORepository()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), foreach(), OnGathererMaterial()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, Perpetuum.Host.Requests, ZoneRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmoModifier(), MiningAmmo(), MiningCycleTimeModifierProperty()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Paint(), Perpetuum.Items

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), OnApplyingEffect(), SetupEffect(), EffectModule()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), return(), Perpetuum, GetHashCode()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), InfoProperty(), Perpetuum.Items

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportToZoneObject

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), MineralScanResultList, Perpetuum.RequestHandlers

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, MarketSetState(), HandleRequest()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, OnNext(), GameTimeObserver()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, GetDictionary(), ICustomDictionary, catch()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, Perpetuum.Services.Trading, GetTradeInfo(), ToDictionary()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), IsCommandBotPrimaryLock(), CombatDrone(), if()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), NpcReinforcements(), NotImplementedException(), GetNextPresence()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, if(), Collect(), Factory(), Perpetuum.Services.ProductionEngine

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint, ToDictionary()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), if(), ExplosionRadiusProperty(), MissileWeaponModule()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), Set(), if(), return()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter, WriteRobotPrices()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete(), HandleRequest()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), ToArea(), Position()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), AnonymousEnlistmentNotification(), Create(), _onCompleted()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), if(), Perpetuum.Data

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, Perpetuum.RequestHandlers, HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, GetAllByAccount(), Perpetuum.Accounting.Characters

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), if(), FreeRoamingPathFinder(), catch()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneSelfDestruct()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), PerpetuumException()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), while(), Perpetuum

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, switch(), SocialFriendRequest

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AddProperty(), AcceptVisitor(), Perpetuum.Modules

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), CreateDeployableItem(), Perpetuum.Zones.PBS

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if(), AcceptVisitor()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, HandleRequest(), Perpetuum.RequestHandlers

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, Open.Nat.Upnp, ResponseMessageBase(), GetNode()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetGenericPortMappingEntry()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach(), using()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, if(), FleeAI(), foreach(), StartRetreatPath()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, SelfDestructCountdownEffect

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), Perpetuum.Zones.Effects, ToDictionary()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), Perpetuum.Log.Formatters, switch(), DefaultLogEventFormatter

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ParentOf(), Perpetuum.AdminTool.Entities, CategoryFlagsNode, ContainsOrEquals()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetExternalIPAddressRequestMessage

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), GetIntrusionStabilityLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), ToInactiveAI(), WriteLog(), Exit()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), foreach(), NotOfTypeHolder(), if()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if(), OnUnitTileChanged()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), foreach(), DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneServerMessage

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantsMode

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), if(), SendVolunteerStatusToMembers(), GetExpiredVolunteers()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): MappingException.cs, if(), ArgumentNullException(), GetObjectData(), Open.Nat.Exceptions

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, BuildPacket()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), using()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), IZoneUnitReader, Perpetuum.Zones.ZoneEntityRepositories

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MissionsModule

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, HandleRequest(), LoadAccount(), SignInRequestHandler()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetContainer(), SetCorporation()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, _characterFactory(), CreateNewCharacter(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), AllianceGetMyInfo, Perpetuum.RequestHandlers

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDeselect()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, HandleRequest(), CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets, Compute()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), ICorePumpHandler, Perpetuum.Zones.PBS, TransferToConnections()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), PBSEventArgs(), Perpetuum.Zones.PBS

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), foreach(), ItemSupply()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAll(), HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, Perpetuum.RequestHandlers, HandleRequest()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, HandleRequest(), ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), IUnitVisibility, Perpetuum.Units

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), OnPropertyChanging(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMoveUnit()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), IConvertible, Perpetuum.Converters

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, Roll(), PinToString()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, ServerShutDownState(), HandleRequest()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionLog()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, AccountList(), HandleRequest()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoSet(), HandleRequest()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances(), HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), ISessionManager, Get(), Perpetuum.Services.Sessions

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest(), GetJoinChannelData()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Perpetuum, Remove()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, GetZone(), foreach(), ContainsZone(), if()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), GetAllByCorporation(), CorporationApplication(), ToDictionary()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, return(), CombineHashCodes()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, foreach(), SendPackets()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, if(), OnSelectedPickItemChanged()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), AlarmStart, Perpetuum.RequestHandlers.Zone

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), MailEventReport(), SendWelcomeMail(), if()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), if(), TryGetPlayer(), GetPrimaryLockedTileOrThrow()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelList()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), HandleRequest()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, EventMessageSimple()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Scan(), Perpetuum.Zones.Artifacts.Scanners

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): IState.cs, Exit(), Update(), AnonymousState(), Enter()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), CharactersOnline(), Perpetuum.RequestHandlers.AdminTools

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), DoSelectNpcsFromPool(), CreateAndAddFlock(), if()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), GetAlliedTurretsByPlayers(), GetGangMembersByGangId(), Perpetuum.Zones

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), Perpetuum.Zones.NpcSystem, if()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), Perpetuum.AdminTool.Editing, ExecuteAsync()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, GetCurrentDayTime(), IGameTimeService

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), SignIn(), Perpetuum.RequestHandlers

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), GetCapacityInfo(), IsEnoughCapacity(), if()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), OnBuild(), if(), OnValidate()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), catch(), if(), foreach()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionServerInfo()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription(), ConvertTilesToList(), LoadEnvironmentSql()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, AmmoProperty(), CalculateValue()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), OnAddItemClick(), Perpetuum.AdminTool.Views

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): Effect.cs, if(), OnRemoved(), Effect(), foreach()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), EndMassProduction(), foreach(), return()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat(), return(), CompareTo()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), ZoneRemoveObject(), Perpetuum.RequestHandlers

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), OnDispose(), OnNext(), Create()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IIDGenerator

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), Perpetuum.Data, catch()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), if(), GiveExtensionPointsToAccounts(), InformAffectedCharacters()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, GetNominalExtensionPoints(), Perpetuum.Services.ExtensionService

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxLogList

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), if(), GetProbability(), OnTargetScanned()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), CreateRobotFittingPresetFromRecord(), GetAll(), Get()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, SetupEffect(), if(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, foreach()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), Node(), return(), NormalRoamingPathFinder()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), ProductionDataAccess(), foreach(), GetDecalibration()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), if(), GetCalibrationDefault(), foreach()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), return(), Perpetuum

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter(), Update()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks, Update()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), CompareTo(), AddIndustrialValue()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), OnPropertyChanged(), catch(), TryAdd()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), WriteHarvestLogToSql(), foreach(), HarvestLogHandler()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, Perpetuum.Robots.Fitting, DeleteById()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Update(), Reset(), if(), Perpetuum.Timers

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, Build(), foreach(), Create()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), if(), OnUpdating(), Perpetuum.Zones.Terrains

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, ServerMessage, HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), Perpetuum.RequestHandlers, SetMaxUserCount()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), ProductionItemInfo(), Perpetuum.Services.ProductionEngine

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), if(), AccountCreditHandler(), ProcessCreditQueue()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), using(), EconomyRepository(), if()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, ILogEventFormatter, Format()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), Perpetuum.Services.Sparks, SparkExtension

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetThresholds(), GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), UnitUpdatePacketBuilder(), Perpetuum.Units

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), Perpetuum.Groups.Gangs, IsMember()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadSeasonUsageAsync(), LoadAllPackagesAsync()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), OnBuild(), Perpetuum.Items.Templates, Create()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, if(), foreach(), Perpetuum.Items.Templates, OnBuild()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, GetEnums, HandleRequest()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Build(), GetOrThrow(), Perpetuum.Robots

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), GetEffects(), Perpetuum.RequestHandlers

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, if(), GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), Perpetuum.AdminTool.Entities, if(), while()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), foreach(), DrawRamp(), for()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRetreatProperty()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, Perpetuum.Accounting.Characters, SetCharacter(), SetInvolvedCharacter()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Add(), Remove(), GetEnumerator()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnAction(), if(), OnRepair()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), Perpetuum.Deployers, ItemDeployerHelper()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), if()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), if(), ContainerHelper(), GetWithItems()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel(), CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), TotalOut(), OnPropertyChanged()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, IDiscordPinStateRepository, Upsert()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary(), ISmartCreatureGroup

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), WriteNPCStateAnnouncerLog(), NpcStateAnnouncer()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), SparkRepository(), if()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), ShiftedConsumerTimer(), IsPassed()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, using()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), foreach(), if()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), if(), RobotComponentTemplate()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), ContainerFinder(), if()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), Equals(), if()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), ExtensionRemoveLevel(), foreach()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), GenxyString(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), WriteLog()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), HunterApproachAI(), if()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), BaseReown(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), ReprocessSessionMember(), if()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), if(), UpdateStatus()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), if(), PerpetuumException()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), if(), MobileWorldTeleport()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), UnitScanner(), Visit()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), foreach(), if()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), if(), OnThreatUpdated()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, ItemDeployer(), Deploy(), LogTransaction()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), if(), ConvertFromString()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), AddItemTradeInfo(), Visit()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), if(), Equals()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), ConfirmRetreat(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, Dispose(), AddError()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), SetupEffect(), ApplyEffectToTargets()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), if(), ToAttackCombatDroneAI()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, foreach(), Build()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), Perpetuum.Accounting, GetByAccountTransactionType()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), RoamingState(), if()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), OnDebugLOS(), IsInLineOfSight()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), return(), CreateItem()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), VisitTerrainLock(), LockPacketBuilder()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), while(), ChassisBonusRow()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), OnPropertyChanged(), ToString()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), TimedProcess(), ProcessDecorator()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), AddProperty(), if()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Warning(), Info()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), HarvestingAmountModifierProperty(), AddEffectModifier()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), PerpetuumException(), RobotTemplateUpdate()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), for(), MineralScanResultBuilder()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), PerpetuumException(), if()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels, CreateAndJoinChannel()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline, HandleRequest()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), if(), SteamListAccounts()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), if(), RandomMission()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), OnValidate(), RobotInventoryTemplate()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageUsageRow(), PackageRepository()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), Perpetuum.Units, TryGetOptionalPropertiesForLooting()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), FlockRepository(), while()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), foreach(), if()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), if(), OnPropertyChanged()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), Perpetuum.Zones.LandMines, CreateDeployableItem()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), if(), RetreatCombatDroneAI()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), CorporationSetInfo, Perpetuum.RequestHandlers.Corporations

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), if(), GetStandingServerEntityToPlayerHierarchy()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), if(), OnStateChange()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, GetRobotInfo(), PerpetuumException(), if()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneFixPBS

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), if(), Select()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), if(), OnIndustrialValueUpdated()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), CollectProductionComponents(), ProductionComponentCollector()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), return(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Perpetuum.Players, Update()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), CreateStateMessageBuilder(), SendStateToAll()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), Equals(), ToString()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), SendMessageToAll(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), if(), foreach()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, Equals(), GetHashCode()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), if(), CharacterCreate()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), SetBalance(), OnBalanceUpdating()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), foreach(), if()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), Equals(), if()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, Perpetuum.Units, CoreRecharger

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, IEntityServices, Perpetuum.EntityFramework

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), New(), SessionID()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), GameTimeService(), RefreshCurrentDayTime()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), if(), Perpetuum.Services.ExtensionService

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), GetGangMembers(), SendPacketToGang()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), ModuleTemplate(), if()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), foreach(), catch()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), if(), foreach()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), RandomWalkableAroundPositionFinder(), for()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), for(), if()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Open.Nat.Pmp, PmpConstants.cs, PmpConstants.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2434 - "Entity (Community 2434)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): SocialState.cs, Perpetuum.Services.Social, SocialState.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Open.Nat, Finalizer.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateField.cs, AggregateField.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): LockType.cs, Perpetuum.Zones.Locking, LockType.cs

### Community 2428 - "Entity (Community 2428)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): Open.Nat, PortMapper.cs, PortMapper.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs, Perpetuum.Accounting

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, ProtocolType.cs, Open.Nat.Enums

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): TradeState.cs, Perpetuum.Services.Trading, TradeState.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

