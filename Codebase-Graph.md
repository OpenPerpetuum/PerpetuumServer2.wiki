# Graph Report - src  (2026-05-29)

## Summary
- 20108 nodes · 33972 edges · 2648 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `EquipModule` - 3 edges
2. `RelocateItems` - 3 edges
3. `ILootItemRepository` - 3 edges
4. `IWeatherService` - 3 edges
5. `PackItems` - 3 edges
6. `ListContainer` - 3 edges
7. `LootItemRepository` - 3 edges
8. `TrashItems` - 3 edges
9. `UnstackAmount` - 3 edges
10. `EntitiesModule` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, JumpTo(), IsDevModeEnabled(), SaveLayers(), RenameCorp(), EPBonusSet(), CountOfPlayers(), ZoneLockDecor() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, Build(), ApplyEffectPropertyModifiers(), ApplyPvPEffect(), switch(), StopMoving(), return() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, CreateFromRecord(), CreateAndSolveTargets(), CollectCompletedTargets(), CollectActiveCPRGDefinitions(), AddToSelectedMinerals(), AddToSelectedLocations(), AddToSelectedItems() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckNickAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), ReloadContainerOnZone(), ReferenceEquals(), GetByNick(), GetByEid(), SendItemErrorMessage() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, UpdateUnitVisibility(), UpdateCorporationOnZone(), UpdatePlayerVisibility(), RemoveSelfTeleportEnablerEffect(), ReloadContainer(), RemoveFromZone(), IsInSameCorporation() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), TryCopyDefinitionFromPrimaryLinkedTarget(), ToDictionary(), ProcessMyQuantity(), PopNpcRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, Exists(), CorporationLoggerFactory(), ToDictionary(), SetPrivateProfile(), SetPublicProfile(), CanSetTaxRate() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, TakeLoots(), SetType(), lock(), IsInLootRange(), IsFieldContainer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, DrillMineralEventInfo(), CreateSubmitItemEventInfo(), LockUnitZoneTarget(), KillZoneTarget(), LockUnitEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, GenxyReader(), for(), parser(), ParsePosition(), Decode(), Area() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, NotImplementedException(), LogTransaction(), GetEPData(), GetEpBonusFromSubscription(), GetEpBonusFromEvent(), AddExtensionPoints() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), SendTerrainData(), ResetLogoutTimer(), SendBeamIfVisible(), HandleEnablePvp(), HandleControlCommand(), HandleDeployItem() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, PopNpcRandomTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, TeleportMissionTarget(), UseItemsupplyMissionTarget(), KillRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, FinishLeave(), DeleteYellowPages(), Perpetuum.Groups.Corporations, IsStandingMatch(), LoadCorporationMembersWithAnyRole(), Start() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, GetFacilitiesByBaseEid(), ForceEndAllProduction(), GetComponentsList(), GenerateReturningRandomComponentsResult(), Refine(), QueryCPRGForge(), PrototypeStart() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, SearchForPossibleSpots(), Scale(), SearchForMinimalAmountOfStructures(), SearchForMinimalAmountOfSpots(), GetRandomNpcAmountByLevel(), GetRandomNpcMaximum(), GetPossibleStructureTargets() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, CalculateResultingPoints(), CalculateCPRGForgeTimeSeconds(), GetPointExtensionBonus(), GetFacilityInfo(), GetMaterialExtensionBonus(), GetFacilityPoint() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnershipPrivateInfo(), GetOwnershipInfo(), GetOwnerRefundMultiplier(), PublishSAPEvent(), Perpetuum.Zones.Intrusion, GetDockingRightsStabilityLimit(), ClearSiteMessage() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, IsAnyBlockingInRangeWithBeams(), HandleNodeDead(), TryMovePlayerOutOfRadius(), SendPBSDockingBaseCreatedToProduction(), SendPBSDockingBaseDeleteToProduction(), CheckSlopeInRadiusWithBeams(), catch() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, SendTargetStatusToGangAsync(), SendTargetStatusToGang(), SendTargetStatusToGangOnCommitted(), AdvanceTarget_Prototype(), AdvanceTarget_ReachPosition(), AdvanceTarget_PopNpc(), AdvanceTarget_MineralDrilled() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, WriteLog(), NullReinforceHandler, ModifyReinforceEnd(), NormalState(), Update(), ToVulnerable() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, catch(), CacheMissionData(), FilterRequiredExtensions(), CreateSlimMissionInfo(), CreateLocationsDictionary(), CreateLocationInfo(), GetMissionIdsByAgent() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_drill_mineral(), Visit_MissionTarget_dock_in(), Visit_MissionTarget_lock_unit(), Visit_MissionTarget_find_artifact(), Visit_MissionTarget_harvest_plant() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, SetDeconstructionRight(), Save(), return(), SendNodeUpdate(), TrashMe(), DoExplosion() (+30 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.05
Nodes (38): Market.cs, AddDevItemsToMarket(), AddCategoryToMarket(), for(), CreateWithRandomEID(), CreateSellOrder(), IsOnGammaZone(), GetVendorEid() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, IsInRangeOf3D(), GetTwentyFourNeighbours(), IsEqual2D(), GetWorldPosition(), PointF(), Perpetuum.Zones, OffsetInDirection() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, catch(), AmmoUnloadState(), AmmoLoadState(), DecreaseCore(), CreateFromCurrentAmmo(), CheckCore() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, NotImplementedException(), OnBeforeRemovedFromZone(), OnBroadcastPacket(), VisitRobotInventory(), GetContainer(), FullArmorRepair(), FullCoreRecharge() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, AddParticipantsToInfo(), CreateTargetsInProgress(), ComputeParticipantBonusMultiplier(), DeleteParticipants(), SumRewardsFromTargets(), SpawnTargets(), SubtractFetchItemsFromComponents() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnCharacterDeselected(), if(), HandleRsaPacket(), ISession, SelectCharacter(), SendMessage() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, SendEventToNetwork(), RemoveAllConnections(), RemoveConnectedObject(), return(), WriteLog(), ToDictionary() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, DeleteByStrucureEid(), CreateTargetInProgress(), CountTypeOnZone(), CopyMySecondaryDefinitionToTarget(), ModifyWithRecord(), MissionTargetInProgressFactory(), MakeName() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateWallPlaces(), CreateWallMap(), CreateStructuresMap(), CreateSlopeBitmap(), CreatePlayersMap(), CreateNPCMap(), CreatePlantsMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, GetActiveHostiles(), CanAddThreatTo(), CalculateMaxCombatRange(), LookingForMiningTargets(), IsFriendly(), LookingForHarvestingTargets(), IsInAggroRange() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateProductionPrice(), CalculateFinalProductionTimeSeconds(), CalculateFinalTimeMultiplier(), CalculateFinalMaterialMultiplier(), LineStart(), GetMaxRounds(), GetSlotExtensionBonus() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, IsOnGammaZone(), IsInDockingRange(), IsInRangeOf3D(), GetPublicCorporationHangarStorage(), GetPublicContainer(), GetPublicContainerWithItems() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, PostMassProduction(), PerpetuumException(), Perpetuum.Services.ProductionEngine, ToString(), VALUES(), IsAtZero(), GetTimeMultiplier() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, DespawningTargettedPortal(), AcceptVisitor(), Deploy(), LogTransaction(), IsHostileFor(), IsUsageExceeded() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, PublishMessage(), ProductionStabilityGain(), ProductionStabilityLoss(), InsertDockingRightsLog(), InformPlayersOnZone(), InitStabilityListener(), values() (+22 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (30): SeasonService.cs, SeasonService.cs, for(), DeliverTierReward(), DeliverObjectivePackage(), OnCharacterLogin(), if(), NotifyOnlinePlayersSeasonStarted() (+22 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, PutLong(), PutInt(), Position(), AppendArea(), AppendUShort(), AppendPosition(), AppendStream() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, LoadIsOnTrainingZone(), GetTimeExtensionBonus(), IsOnTrainingZone(), ToString(), SetConnected(), SendFacilityInfo(), RemoveStorage() (+21 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnOnlineStatusChanged(), OnEnterZone(), OnConnectionDeleted(), if(), GetDebugInfo(), GetFacilityLevelBase() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, Insert(), if(), IMarketOrderRepository, GetOrdersToCleanup(), Delete(), cast() (+20 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, MassproduceMissionTarget(), LockUnitMissionTarget(), LootItemMissionTarget(), DrillMineralMissionTarget(), DockInMissionTarget(), AcceptVisitor() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (28): SeasonRepository.cs, InsertTierClaim(), GetTiers(), InsertRedeemableItems(), GetParticipantRankings(), Perpetuum.Services.Seasons, InvalidOperationException(), MarkObjectiveBonusAwarded() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, Get(), DeliverTransportAssignmentAsync(), DockingBaseKilled(), GetRunningTransportAssignments(), GetMaxOwnedAssignments(), GetOrCreateTransportStorage(), TryDeliverPossibleTransportAssignments() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetLockByPosition(), GetLockByEid(), GetLock(), while(), ValidateLock(), Update() (+20 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Transfer(), StartVote(), GetInfoDictionaryForMember(), foreach(), Get(), SetVoteTopic(), RemoveMember() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, GetBandwidthUsage(), CheckAccessAndThrowIfFailed(), ForceDailyOffset(), FeedWithItems(), ModifyConstructionLevel(), IsReinforced() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, NpcGotKilledInAway(), not(), MissionTargetAdvancedSingle(), if(), GetTargetInProgress_and_missionInProgressByTargetType(), GetTargetInProgress_and_missionInProgress() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, UpdateLogout(), Update(), SendStartLogoutPacket(), SendPacket(), SendCancelLogoutPacket(), SendBeam(), OnStopped() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnInsertToDb(), OnEnterZone(), OnDeviceCreated(), GetNoticedUnits(), GetAllPossibleMembersToInfom(), GetDespawnHelper(), OnDead() (+19 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertDictionary(), ConvertDateTime(), ConvertDecimalArray(), ConvertDecimal(), ConvertLongArray(), ConvertGenxyString(), ConvertIntList() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Character.cs, Character(), LogTransaction(), GetWallet(), if(), DeleteAllSpentPoints(), CreateErrorMessage(), CharacterFactory() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, SendBulletinUpdate(), return(), select(), PerpetuumException(), InsertEntry(), IBulletinHandler (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Container.cs, CheckAccessAndThrowIfFailed(), CheckAccess(), AcceptVisitor(), AddChild(), RebuildTree(), PerpetuumException(), Perpetuum.Containers (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, SetTopic(), SessionOnCharacterSelected(), SetPassword(), SetMemberRole(), KickOrBan(), GetPublicChannels(), JoinChannel() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetSlotExtensionBonus(), GetAdditiveComponentForTime(), GetMaterialExtensionBonus(), GetFacilityInfo(), foreach(), EndPrototype() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, Perpetuum.Groups.Corporations, RegisterCharacterToDocument(), RemoveFromAllDocuments(), RemoveViewer(), UnRegisterCharacterFromDocument(), GetRegistered() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Zone.cs, AddUnit(), ProcessUpdatedUnits(), OnUnitDead(), Perpetuum.Zones, OnUnitUpdated(), Update(), Zone() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetCorporationTopScores(), GetCorporationScores(), AddToZone(), AppendPlayerTopScoresToPacket(), BuildSAPInfoPacket(), SAP(), SendSapInfoPacketToPlayers() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, while(), TryCopyQuantityFromSecondaryLink(), TryCopyQuantityFromPrimaryLink(), SetDefinitionAsMineralFromPool(), ScalePrimaryQuantityByType(), ScaleQuantityWithMissionLevel(), SetDefinitionAsCPRGFromPool() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, Back(), AddObjectiveRow(), AddTierRow(), ApplyTimeText(), OnEndTimeChanged(), Next(), OnCurrentStepChanged() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, HandleBossOutpostDeath(), GetHashCode(), GetNextSpawnTime(), HandleBossOutpostAggro(), CommunicateDeath(), AnnounceDisappearance() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, AcceptVisitor(), AddChild(), GetOrLoadParentEntity(), ClearChildren(), GetFullTree(), EnlistTransaction(), TryAcceptVisitor() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, GetByCorporation(), CreateProductionInProgressFromRecord(), GetByCharacter(), Factory(), CalculateDurationSeconds(), SendProductionEventToCorporationMembersOnCommitted(), return() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IsLockValidTarget(), foreach(), if(), IndustrialAI(), GetValidLocks(), while() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, CollectRunningGangMissions(), TryCreateMission(), RunningMissionsCount(), RunningMissionList(), ResetMissionInProgressCollector(), StartMission(), Update() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnConnectionCreated(), if(), GetDebugInfo(), ModifyConstructionLevel(), DoExplosion(), AcceptVisitor() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Factory(), CorrectZone(), Update(), switch(), while(), using() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, GetTargetsByProgressUpdate(), GetKioskMissionInfo(), GetDefinitionAndQuantityInfo(), GetArtifactTargets(), Factory(), Update(), SubmitItemToKiosk() (+15 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, IsValidSlotTo(), IsUsedSlot(), Initialize(), GetSlotFlagMask(), IsValidModuleSlot(), GetOrThrow(), CheckUniqueModule() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, LeaveAllChannels(), JoinChannel(), KickOrBan(), IChannelManager, CreateChannel(), Announcement() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, SendDrawFunctionFinished(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MakeASnapshot(), SaveInfoAsync(), while() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, GetPrimaryHostile(), FindNewAttackPositionAsync(), foreach(), FindNewAttackPosition(), FillModuleActivators(), BuildCombatModuleActivators(), Enter() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, switch(), PerpetuumException(), ModuleAction(), OnAction(), Perpetuum.Modules.Weapons, DoAction() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, Perpetuum.Groups.Corporations, if(), IVoteHandler, InsertVote(), VoteEntry, VoteHandler (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, foreach(), Exit(), Enter(), FindSpawnPosition(), RunTask(), OnExit() (+15 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, LoadProductionsInProgress(), InitProductionDescriptions(), IsProducible(), InitLoadFacilities(), AddToRunningProductions(), AddFacilityToCache(), ProductionProcessor() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CollectHangarRent(), CheckAccessAndThrowIfFailed(), catch(), AddLogEntry(), TryFindContainerRoot(), ToDictionary(), switch() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): Player.cs, using(), DockToBase(), ApplySyndicateAreaEffect(), ApplySelfTeleportEnablerEffect(), DieAndDropLoot(), UpdateCombat(), SetCombatState() (+14 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, OnAction(), InitState(), LOSCheckAndCreateBeam(), LockChangedHandler(), UpdateRelatedProperties(), Unequip(), Update() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnInsertToDb(), OnEnterZone(), OnUpdate(), OnOnlineStatusChanged(), TryCollectCoreConsumption(), ToDictionary(), Perpetuum.Zones.PBS.EffectNodes (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, AddInsurance(), SendEmptyCorporationInsuranceList(), select(), RemoveAll(), Perpetuum.Services.Insurance, GetInsurancePrice(), GetCorporationInsurances() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, SubscribeLayerUpdatedEvents(), switch(), TerrainUpdateMonitor(), TerrainUpdateInfo(), CreateUpdatePacket(), AddUpdateInfo() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAllVisibleMarketsFor(), GetAveragePriceByMarket(), GetAllDefaultMarketsEids(), GetGlobalAverageHistory(), in(), Init() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ResearchQuery(), RealMaxSlotsPerCharacter(), ResearchLab, RemoveStorage(), GetMaterialExtensionBonus(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetFacilityInfo() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, SetValue(), Update(), OnUpdated(), MineralNodeEventHandler(), OnExpired(), OnDecrease() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, CollectConfigMissionByLocation(), CheckSuccessAndFailMissions(), ChechBranchingMissionTargets(), SetTriggeredMissions(), MissionDataCache(), ResetMissionDataCache(), PerpetuumException() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, CalculateCurrentEp(), AddExtensionPoints(), AddExtensionPointsBoostAndLog(), AddExtensionPointsSpent(), UnlockEpAndReset(), PackageGenerateAll() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): Item.cs, OnPropertyChanged(), Initialize(), GetPropertyModifier(), Item, UpdateRelatedProperties(), while(), CreateWithRandomEid() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), PickAttributeChassis_Click(), PickAttributeHead_Click(), PickAttributeInventory_Click(), PickCategoryMain_Click(), PickPrototypeCategory_Click() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_loot_definition() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, action(), ForEachAll(), CountPlantsInArea(), BuildLayerUpdatePacket(), DamageToPlant(), GetMineralLayerOrThrow(), GetMaterialTypeAtPosition() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetItemWorkRangeOrDefault(), GetCoreConsumption(), GetCycleTimeMs(), GetCoreTransferred(), GetTransmitRadius(), IsCoreFull(), IsPlayer() (+13 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, GetOrCreateMissionInProgressCollector(), if(), GetOrAddBonusCollector(), HasCharacterRunningMissions(), SetMissionBonus(), MissionAdministrator(), RemoveCollector() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, VisitWarmUpState(), WarmUpRawCoreState(), WarmUpCoreUserNodeState(), VisitActiveState(), Perpetuum.Zones.PBS, Update(), return() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): SeasonDetailViewModel.cs, AddLeaderboardReward(), Activate(), QueueActivityRateSave(), OnObjectivePropertyChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedTabIndexChanged(), SaveGeneral() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, TakeOver(), _pbsUnit_Dead(), RemoveFromZone(), Perpetuum.Zones.PBS, OnUpdate(), ModifyConstructionLevel(), OnUnitDamageTaken() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetPassword(), SetAdmin(), SetMember(), SetId(), IsOnline(), Equals(), CheckRoleAndThrowIfFailed() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, InsertToDb(), PayOutReward(), Perpetuum.Services.MissionEngine.TransportAssignments, PayCollateralToPrincipal(), GiveToVolunteer(), CashInOnSubmit(), GetContainer() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, foreach(), FillModuleActivators(), FindNewAttackPosition(), FindNewAttackPositionAsync(), Enter(), UpdateHostile(), WriteLog() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, RenumberDisplayOrders(), ReadMissionInProgressByGuid(), UpdateMissionStructure(), using(), Init(), GenerateMissionAtLocationReport(), ForEachTargetDoSomethingByType() (+12 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetLock(), AddLock(), GetFinishedPrimaryLock(), CancelLock(), UnsubscribeLockEvents(), ResetLocks() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, SendNodeUpdate(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets, OnUpdateToDb(), TakeOver(), TryCollectCoreConsumption(), ToDictionary() (+12 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckZoneForDeployment(), CheckRangeToOtherBases(), while(), return(), using(), WaitForLootGenerator(), PushPlayersFromPosition() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, while(), GetExternalIPAsync(), DeletePortMapAsync(), CreatePortMapAsync(), GetAllMappingsAsync(), Open.Nat.Upnp (+11 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CanKick(), CanSetRole(), CompareGang(), CanInvite(), RemoveMember(), if() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, OnCompleted(), SendClientMessageOnComplete(), CheckActiveModules(), BuildMessage() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, if(), Pack(), Initialize(), PackMany(), Unpack(), Repair() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveAll(), RemoveItemsByCategoryFlags(), LoadDefaultMarketsToDictionary(), Init(), if(), InsertGammaPlasmaOrders() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, CreateBeam(), AddProperty(), CalculateEp(), ConsumeAmmo(), catch(), if() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.11
Nodes (19): Mission.cs, RandomMission(), Init(), MatchStandingToLevel(), Perpetuum.Services.MissionEngine.Missions, Filter(), CheckPeriodicMissions(), CheckRequiredStandingsToOtherAlliances() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, CloseAllChannels(), BandwidthHandler(), AddDebugInfoToDictionary(), UseRemoteChannel(), Update(), while() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, Build(), AddLoot(), SendPacketToLooters(), SendLootListToLooters(), PinCodePacketBuilder() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, Equals(), DamageWallOnTile(), GetBlockInfo(), foreach(), return(), ProcessAll(), IsCloserThan() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamManager(), SteamEncryptedAppTicket_GetUserVariableData(), UnixTimeStampToDateTime(), SteamEncryptedAppTicket_BDecryptTicket(), ISteamManager, if() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), SendToCharacters(), SendToCharacter(), SendToClient(), SendToAccount(), ProcessMessageQueue() (+11 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, ToDictionary(), return(), TryCollectCoreConsumption(), OnDead(), IsGoodHighwayTarget(), OnConnectionDeleted(), OnConnectionCreated() (+11 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, IsNPCSpawningOre(), GetNearestNode(), GetNodesWithinRange(), GetNode(), HasMineral(), CreateNode(), AcceptVisitor() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, DeleteAll(), Delete(), IsEmpty(), ILootItemRepository, GetByDefinition() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, Exists(), AppendAllText(), CreateDirectory(), CreatePath(), WriteAllBytes(), ReadAllLines() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SeedTranslations(), SaveAsync(), OnCloneInventoryChanged(), OnCloneLegChanged(), OnCloneSourceChanged(), OnCloneHeadChanged(), NewRobotDialogViewModel() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, if(), HandleMessage(), GetStateMessage(), GetOutpostName(), switch(), Perpetuum.Services.EventServices.EventProcessors (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithPoints(), StabilityAffectingEvent, WithOutpost(), WithOverrideRelations(), WithWinnerCorp(), Perpetuum.Services.EventServices.EventMessages (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, RemoveDespawnEffect(), if(), IUnitDespawnHelper, Perpetuum.Units, DespawnStrategy(), CancellableDespawnHelper() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, AdvanceBonus(), FromRecrod(), DecreaseBonus(), SaveToDb(), MissionBonus(), return() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, UnHealPlant(), SetGroundType(), PlantInfo, Perpetuum.Zones.Terrains.Materials.Plants, return(), IsPlantOnMaximumState() (+10 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (18): Npc.cs, AcceptVisitor(), HandleNpcDead(), for(), GetTagger(), GetDebugInfo(), foreach(), using() (+10 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Update(), WriteLog(), ToGatheringIndustrialDroneAI(), RunModules(), ToAggressorAI(), ToEscortIndustrialDroneAI() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Send(), FromRequest(), extraInfoBuilder(), Factory(), Perpetuum, WithOk(), WithEmpty() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, DropLootFromSecondaryDefinition(), GetAttachedDisplayOrderForContainer(), GetAttachedDisplayOrderForNpc(), IsEveryNTurn(), SpawnNpcOnSuccess(), Perpetuum.Services.MissionEngine.MissionTargets, OnTargetComplete() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, InterzoneGroup(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IsSpawned(), IInterzoneGroup, GetId() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, OnPlayerEnterZone(), OnPlayerAddToZone(), IStrongholdPlayerStateManager, IsSameZone(), SendMessage(), StrongholdPlayerStateManager() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Max(), LimitWithFalloff(), CosineInterpolate(), LinearInterpolate(), unchecked(), while(), ToFixedFloat() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, UseRemoteChannel(), SyncRemoteChannels(), RemoteControllerModule(), SetupEffect(), Perpetuum.Modules, if() (+9 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, SnapshotFriendlyPositions(), ToAggressorAI(), ToHomeAI(), Update(), HasScreeningFriendly(), for(), FindSupportPosition() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ActiveCycleWork(), AcceptVisitor(), PostCoreSubtract(), OnActiveCycle(), OnWarmUpCycle(), OnUpdate(), GetKickStartCoreRatio() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, UseLotteryItem(), using(), HandleServerWideEpBooster(), HandleRequest(), HandlePaint(), HandleRespecToken() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, ContractAnnotationAttribute(), BaseTypeRequiredAttribute(), AspMvcAreaAttribute(), AspMvcControllerAttribute(), AspMvcActionAttribute(), NotifyPropertyChangedInvocatorAttribute() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, FindPath(), foreach(), for(), CompareTo(), Backtrace(), AStarLimited() (+9 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetRepairRatio(), GetMaterialExtensionBonus(), GetRepairPrice(), GetFacilityInfo(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, foreach(), CalculateReward(), CalculateFinalReward(), CollectStandingChanges(), CalculateAllRewards(), MissionStandingChangeCalculator() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, TryDoOperationAndCheckAffectedBySlope(), TerraformingOperation(), tileAction(), TerraformingOperationVisitor, VisitLevelTerraformingOperation(), while(), VisitSingleTileTerraformingOperation() (+9 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), LoadTree(), Perpetuum.EntityFramework, LoadRawTree(), GetFirstLevelChildren_(), GetChildByDefinition() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Add(), CreateLootItemFromRecord(), Delete(), DeleteAll(), Update() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, DeleteComponentFromSql(), CheckReprocessCondition(), DeleteAllComponentsFromSql(), LoadFacilityEidsFromActiveZones(), InsertComponentToSql(), LoadAllLiveFacilityEids(), InsertProductionComponentsForRobotComponent() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): Container.cs, foreach(), AddLogEntry(), CreateAndAddItem(), catch(), using(), RemoveItemOrThrow(), Save() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (16): Market.cs, ForceInsertAveragePrice(), if(), GetDockingBase(), GetTaxChangeLogger(), return(), Market(), PayOutToSeller() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextFloat(), NextByte(), NextBytes(), NextDouble(), using(), Perpetuum (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): Flock.cs, for(), foreach(), GetHomePosition(), GetBehavior(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, CreateBeam(), catch(), CheckEnablerEffect(), using(), LargeDrillerModule(), OnGathererMaterial() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Perpetuum.Zones, foreach(), GetHashCode(), if(), SessionlessPlayerTimeout(), PopulateNewSessionlessPlayers() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, if(), DynamicPresenceExtended(), ExpiringPresence(), foreach(), DynamicPresence(), RemoveFlock() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcPresenceExpired(), MissionStartFromFieldTerminal(), MissionProcessor(), if(), FindMissionInProgress() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootGeneratorItemInfo(), LootService, Perpetuum.Services.Looting, LoadFlockLootInfosFromDb(), if(), Init() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetRandomName(), ToDictionary(), VolumeWrapperContainer, AcceptVisitor(), GetItems(), CheckSubmitConditionsAndThrowIfFailed(), ClearAssignmentId() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, OreNpcSpawner(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), CleanupAllAttackers(), CheckState(), ComputeFieldPercentConsumed() (+8 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, GetValidModifyInfo(), GetBaseEid(), Factory(), GetMarket(), ReturnMarketItem(), ToString() (+8 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, GetNextRelicType(), foreach(), for(), FindRelicPosition(), DoGetRelicListDictionary(), ZoneRelicManager() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, UpdateUnitVisibility(), SentryTurret(), UpdateVisibility(), OnUpdate(), OnAggression(), Kill() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetHealth(), LootItemBuilder(), SetDamaged(), if(), AsRepackaged() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): MainViewModel.cs, SeasonRepository(), OpenSettings(), PackageRepository(), Perpetuum.AdminTool.ViewModels, CommitAsync(), AutoMarketRepository(), ApplyPendingTranslationKeys() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, ReadBody(), Perpetuum.Groups.Corporations, Rent(), OnCreateTerraformProject(), OnCreate(), GetRegisteredMembers(), IsRegistered() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, ReadAllBytes(), IFileSystem, MoveFile(), Perpetuum.IO, GetFiles(), AppendAllText() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableByType(), CreateFromSpot(), CountSelectableSpots(), switch(), SetFindRadius(), LoadByZoneId(), Save() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ContainsIgnoreCase(), LogError(), Delay(), GetXmlElementText(), HasFlag(), string(), Open.Nat.Utils (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, WriteLog(), CollectCoreConsumption(), CleanUpState(), OnEnterZone(), OnConnectionDeleted(), PBSEffectSupplier (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, if(), for(), foreach(), GenerateNewFlagsMap(), DrawPixels(), DrawNpcFlocksOnGraphic(), DrawNpcPresencesOnGraphic() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, ConsumeAmmo(), AddProperty(), CalculateEp(), catch(), OnAction(), DrillMineralEventInfo(), Extract() (+8 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, foreach(), EjectCargo(), catch(), SetTurretType(), OnUpdate(), Save() (+8 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidateTile(), SetPlantInfo(), ValidatePlants(), SpawnPlants(), RenewMaterial(), if(), NatureCube() (+8 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteULong(), WriteLong(), WriteToken(), WritePosition(), WriteString(), WriteFloatBytes(), WriteArray() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), Exists(), CountNonEnabledDefinitions(), foreach(), Get(), EntityDefaultReader() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, if(), OnAction(), CalculateValue(), ConsumeAmmo(), Perpetuum.Modules, switch() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, AllowExtras(), Clamp(), AllowAscii(), return(), RemoveComment(), RemoveSpecialCharacters() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherService(), Update(), Subscribe(), WeatherInfo(), SendWeatherUpdate(), if() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, Perpetuum.Services.Relics, isLifeSpanExpired(), OnUpdate(), OnRemovedFromZone(), UpdatePlayerVisibility(), RemoveFromZone(), ToDebugDictionary() (+7 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCostFromDescriptions(), GetCommon(), GetAllSparkTeleports(), Get(), DeleteAndInform(), CreateSparkTeleport() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RandomFlockSpawner(), OnFlockAllMembersDead(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnFlockAdded(), Update() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): EntitiesViewModel.cs, OpenNewRobotDialogAsync(), OnSelectedCategoryNodeChanged(), OnSelectedRowChanged(), OpenNewItemDialogAsync(), ApplySelectedCategoryToCurrentRow(), TryAddNew(), TranslatedName() (+7 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), EntityRepository(), if(), Delete(), BuildTreeFromList(), while() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, GetRelicListDictionary(), FindRelicPosition(), GetRelicCount(), ForceSpawnRelicAt(), GetNextRelicType(), Update(), Start() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, CheckDeploymentAndThrow(), AddProperty(), ApplyEffect(), ApplyFieldEffect(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectByToken(), RemoveEffectsByType(), RemoveEffectsByCategory(), EffectPropertyUpdateHelper, CanApplyEffect(), Apply(), ContainsOrPending() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, if(), InitializeComponent(), catch(), while(), OnValidateClick(), Perpetuum.AdminTool.Views (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, DeactivateSpark(), GetActiveSparkId(), GetSpark(), ConvertCharacterWizardSparkIdToSpark(), ResetSparks(), SendSparksList(), UnlockedSpark() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, OnUpdate(), if(), MobileTeleport(), OnEnterZone(), GetTeleportDescriptions(), ApplyTeleportCooldownEffect() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, using(), TryDoOperationAndCheckAffectedBySlope(), ZoneTerraformTest, while(), for(), CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendLong(), AppendByte(), AppendInt(), Packet(), CreatePacketHeader(), CombatLogPacket() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithTargetSelector(), WithToken(), WithDurationModifier(), WithRadius(), WithPropertyModifiers(), WithCorporationEid(), SetType() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ArgumentOutOfRangeException(), Equals(), exceptionFactory(), Perpetuum, ThrowIfFalse() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Stop(), Start(), Update(), RemovePBSBase(), ProductionManager() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildInsertObjective(), BuildInsertTier(), BuildInsertLeaderboardReward(), BuildUpdate(), BuildDeleteTier(), BuildDeactivate(), BuildActivate() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitServiceFactory(), UpdateDefaultUnit(), RemoveUserUnit(), ZoneUnitService, RemoveDefaultUnit(), IZoneUnitService (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, MatchesFilter(), OnFilterTextChanged(), catch(), FlocksViewModel(), TryAddNew(), ResolvePresenceName(), SaveAll() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): Gate.cs, UseItem(), Rename(), Save(), ToDictionary(), IsHostileFor(), AcceptVisitor(), GetDebugInfo() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, InsertChunk(), foreach(), if(), Init(), catch(), FlushInsertList() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), SetAll(), SetMany(), Set(), while(), Any() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, FindSpawnPosition(), foreach(), GetActiveReinforcments(), GetHomePos(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, foreach(), BuildTopicFromState(), for(), Abbreviate(), BuildChatAnnouncement(), UpdateState(), Perpetuum.Services.EventServices.EventProcessors (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, ToDictionary(), RelicInfo(), SetPosition(), GetByIDFromDB(), CreateRelicInfoFromRecord(), GetPosition() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ActiveEnergyState(), Init(), EnergyStateFactory(), Enter(), if(), ApplyCurrentEffect(), WarmUpEnergyState() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnSelectedRowChanged(), catch(), OnRowPropertyChanged(), OnFilterTextChanged(), NpcLootViewModel(), MatchesFilter(), TryAddNew() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, OnThresholdPropertyChanged(), DeleteSet(), EquipmentSetsViewModel(), OnSelectedSetChanged(), LoadSetDetailAsync(), CreateSet(), AddThreshold() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, if(), CreateAndAddFlock(), foreach(), GrowingPresence(), for(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IsValid(), KeepOutDist(), NormalizeNoise(), MineralNodeGeneratorBase(), while(), IsKeepOutMaterial() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetDockingBase(), GetDockingBaseEid(), AddNewCharacter(), GetBySchool(), DefaultCorporation(), return() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, LoadAvgPointsPerDayAsync(), LoadActiveLast7DaysAsync(), LoadAllSeasonsAsync(), LoadActivityRatesAsync(), Perpetuum.AdminTool.Seasons, LoadTop10LeaderboardAsync(), LoadTodaysDailyObjectivesAsync() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, if(), Perpetuum.Services.Channels, Insert(), HasMembers(), IsMember(), GetAllByCharacter() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), RemoveSelected(), ResolveEntityName(), ReloadAsync(), ResolveTemplateName(), RobotTemplateRelationsViewModel(), MatchesFilter() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetActive(), SetDescription(), SetId(), SetLandingSpot(), SetListable(), if(), Factory() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetTrainingDockingBase(), GetPublicCorporationHangarStorage(), GetProductionFacilities(), GetPublicContainer(), GetStationService(), LoadUnitOrThrow(), Perpetuum.Units.DockingBases (+6 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, if(), IEscalatingFlocksReader, GetMaxLevelForPresence(), IEscalatingPresenceFlockSelector, GetFlocksForPresenceLevel() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingRepository, StandingInfo(), Perpetuum.Services.Standing, Delete(), CreateStandingInfoFromRecord(), InsertOrUpdate() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): Egg.cs, CheckSummoners(), AcceptVisitor(), RemoveFromZone(), OnUpdate(), EndProgressBar(), Perpetuum.Zones.Eggs, Egg() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToDictionary(), TryGet(), ToString(), Perpetuum.EntityFramework, GetOrThrow(), Get() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): Area.cs, ForEachXY(), FromRectangle(), ContainsInInnerCircle(), GetOffset(), GetHashCode(), ToString(), Perpetuum (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, FieldTerminal(), AcceptVisitor(), catch(), GetPublicContainer(), OnRemovedFromZone(), Perpetuum.Units.FieldTerminals (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, WriteStandingLog(), AddMany(), CreateStandingsHolder(), GetReputationFor(), GetStandingLogs(), GetStandingsList(), ToDictionary() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnHeadDefinitionChanged(), ModuleData, for(), OnChassisDefinitionChanged(), CategoryFlagsMask(), ToInt(), RobotTemplateEditorViewModel() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, foreach(), OnAddLanguageClick(), OnAddKeyClick(), OnLanguagesChanged(), OnReloadClick(), OnDataContextChanged(), while() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), using(), SeasonRepository(), VALUES(), WITH(), while(), LeaderboardEntryRow() (+6 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, CreateGang(), ChangeLeader(), PerpetuumException(), SetRole(), RemoveMember(), GangManager() (+6 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), CreateRelicSpawnInfoFromRecord(), GetRate(), GetPosition(), GetAll(), Perpetuum.Services.Relics (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), SpawnFlock(), Init(), if(), DynamicPoolPresence() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), Get(), CreateFromRecord(), DeleteById(), Factory(), DeleteAll() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, if(), GetCleanDamages(), GetExplosionRadius(), GetPropertyModifier(), CalculateCleanDamages(), WeaponAmmo (+6 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), Perpetuum.Modules.Terraforming, PerpetuumException(), SimpleTileTerraformingOperation(), switch(), LevelTerraformingOperation() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, AddEffect(), ZoneEffectHandler(), OnZoneEffectRemoved(), Perpetuum.Zones.Effects.ZoneEffects, OnZoneEffectAdded(), RemoveEffect() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), GravelRepository(), foreach(), GetAll() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, LoadCorporationsFromDb(), PrivateAlliance, return(), Perpetuum.Groups.Alliances, Create(), GetCharacterMembers() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), SpreadDecorDelete(), UpdateDecorSql(), SpreadDecorChanges(), SampleDecorEnvironment() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPathAsync(), FindPath(), PathFinderNodePassableHandler(), OnProcessNode(), OnPathFinderDebug(), PathFinderNode() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, Perpetuum.Services.Relay, LoadRedeemableItemById(), ListGoodiePacks(), RedeemableItem(), RedeemPackBySelection(), GetNonRedeemedCampaignIds(), CreateItems() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, SelectScreenFriendly(), Perpetuum.Zones.NpcSystem.AI, IsValidCoverPosition(), Point(), IsAtScreenTarget(), Update(), ToHomeAI() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, NewItemDialog(), Close(), if(), InitializeComponent(), PickPrototypeCategory_Click(), PickCalibrationAttribute_Click() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): SeasonAdminCommandHandlers.cs, SeasonAddRate(), Perpetuum.Services.Channels.ChatCommands, SeasonActivate(), SeasonAddLeaderboard(), SeasonAddObjective(), SeasonStatus(), SeasonDeactivate() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, BuildEnglishNameMap(), AddItem(), NewPackage(), PackagesViewModel(), OnSelectedPackageChanged(), OnFilterTextChanged(), LoadSelectedDetailAsync() (+5 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, WriteCommandsToFile(), WaitForStop(), TryInitUpnp(), switch(), SteamManager(), TerrainFactory(), Start() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadByOwner(), LoadRawTree(), GetName(), LoadTree(), Insert(), GetChildrenCount(), CreateEntityFromRecord() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Contains(), switch(), using(), Start(), OnSessionRsaKeyReceived(), OnConnectionAccepted(), IsOnline() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StartShutdown(), StateToDictionary(), StopShutDown(), CancelShutdown(), SendToAll(), Perpetuum.Host (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, foreach(), DoTeleport(), CreateRewardItems(), Factory(), CharacterWizardInfo(), Perpetuum.Zones.Teleporting.Strategies (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): Position.cs, IsInRangeOf2D(), GetRandomPositionInRange2D(), GetUlongHashCode(), for(), Equals(), if(), Point() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SampleDecorEnvironment(), SpreadDecorDelete(), SpreadDecorChanges(), Perpetuum.Zones.Decors, DecorObjectsToDictionary(), Initialize() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), Perpetuum.Services.MissionEngine.AdministratorObjects, RemoveMissionInProgress(), NofRunningMissions(), MissionInProgressCollector, GetMissionsInProgress() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), RemoteCommandTranslatorModule(), Perpetuum.Modules.RemoteControl, OnStateChanged(), OnAction(), if() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, NpcSpawnEventHandler(), foreach(), GetHomePos(), HandleMessage(), GetNextWave(), CleanupAllAttackers(), catch() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, OnProcessOutputPacketData(), OnProcessOutputRawData(), IsConnected(), OnDisconnected(), Perpetuum.Network, Send(), StartSending() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, if(), DeleteMail(), foreach(), catch(), WriteMailToTargets(), OpenMail() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, return(), while(), Perpetuum, IsCategory(), foreach(), GetCategoryFlagsMask() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, NullMineralNodeRepository, foreach(), Insert(), MineralNodeRepository(), GetAll(), Delete() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), GeoScannerModule(), ConsumeAmmo(), MiningProbeAccuracy(), if(), UpdateProperty() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadAllianceRaces(), LoadCorporationInfo(), LoadAll(), IsAllianceDefault(), GetAllianceEidByCorporationEid(), GetPureCorpsByAlliance() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Perpetuum.Services.Relics, GetRelicInfo(), IsAlive(), IRelic, Init(), ToDebugDictionary() (+5 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, lock(), ActiveLayer(), catch(), if(), Update(), ProcessLayerActions() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, CalibrationProgram(), CheckTargetForForgeAndThrowIfFailed(), IsBetterThanOther(), AcceptVisitor(), if(), ToDictionary() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), OnCloneSourceChanged(), NewItemDialogViewModel(), SaveAsync(), Perpetuum.AdminTool.ViewModels, LoadCloneAsync(), CanSave() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, ReleaseSessionMappings(), ReleaseAll(), RenewMappings(), Open.Nat, NatDiscoverer, DiscoverDevicesAsync() (+5 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, ResolveSpawnName(), SaveAll(), RemoveSelected(), TryAddNew(), PresencesViewModel(), OnSelectedRowChanged(), OnRowPropertyChanged() (+5 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckCombatState(), CheckPvpState(), CheckActiveModules(), CheckFieldTerminalRange(), CheckContainerType(), while() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateAlignedDebugBeam(), CreateBeams(), builderAction(), CreateBeam(), SendBeamsToPlayer() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, IsValidPosition(), ILayerFileIO, FindPassablePointInRadius(), DoAoeDamageAsync(), IsTerrainConditionsMatchInRange(), FindWalkableArea(), UpdateCorporation() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), UpdatePseudoThreats(), RemovePseudoThreat(), RecalculateMaxCombatRange(), LookingForHostiles(), RecalculateOptimalCombatRange(), if() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): Area.cs, FromRadius(), Intersect(), SqrDistance(), if(), Slice(), Equals(), Clamp() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, if(), Create(), foreach(), Perpetuum.Reactive, OnError(), OnCompleted() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, AllianceRoleHistory(), AllianceNameOrNickTaken(), IsAnyRole(), GetAllianceEidByFractionString(), if(), GetAllianceInfo() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), UpdateGrid(), TerrainUpdateNotifier(), foreach(), Perpetuum.Zones.Terrains, if() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, while(), Receive(), Search(), if(), Open.Nat.Discovery, RaiseDeviceFound() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, PlayerItemProgress, GetItemInfo(), IsInRangeOf3D(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), while() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Position(), SaveLayers(), GetZ(), if(), GetPosition(), IsWalkable() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), OverheatHandler(), ItemPropertyModifier(), Perpetuum.Robots, ProcessOverheat(), lock() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), if(), switch(), Perpetuum.Services.MissionEngine, Start(), Factory() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SwitchZoneDegrade(), LockOrUnlockZoneLayers(), HandleLocalRequest(), SendMessageToAll(), if(), catch(), CheckZoneId() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, GetPrototypeDefinition(), CreateRefineResult(), Factory(), ToString(), UpdateUsedComponents(), SpawnRequiredComponentsAdmin(), ProcessComponentRequirement() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), OnRemoveClick(), OnReloadClick(), OnShowFlocksClick(), if() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Serialize(), Perpetuum.Services.Relay, IServerInfoManager, SaveServerInfoToDb(), PostCurrentServerInfoToWebService(), GetServerInfo() (+4 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetActivePresence(), for(), Perpetuum.Zones.NpcSystem.SapAttackers, HasActivePresence(), if(), NotImplementedException() (+4 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ToDictionary(), GetAllByFacility(), GetAll(), Delete(), foreach(), ResumeProduction(), if() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, HandleRequest(), if(), using(), Perpetuum.RequestHandlers (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), OnUpdate(), IsHostilePlayer(), IsDetected() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): AutoMarketRepository.cs, RefreshNowAsync(), LoadPricingTraceAsync(), LoadOrdersAsync(), LoadTradeListAsync(), Perpetuum.AdminTool.AutoMarket, LoadNicFlowAsync(), LoadConfigAsync() (+4 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionName(), GetExtensionsByAggregateField(), GetRequiredExtensions(), GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetExtensionByName(), GetExtensionIDByName() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithBulletTime(), IBeamBuilder, Perpetuum.Zones.Beams, Build(), Beam(), WithType(), WithSource() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, ClientConnection(), Connect(), EnqueueCompletionSource(), SendHandshakeAsync(), Perpetuum.Network, SendAsync() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), PublicCorporationHangarStorage(), GetParentDockingBase(), PerpetuumException() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Stop(), SendTerrainData(), SendBeam(), SendPacket(), ResetLogoutTimer(), SendBeamIfVisible() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, NextWaveReady(), RunTask(), IsValidSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, SetSpawnDelay(), IsLocalRadiusClearForBase(), foreach() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), ToString(), GetHashCode(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsRoamingPosition(), for(), FindNextRoamingPosition() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetProbeInfo(), GetRegisteredCharacters(), GetMaxRegisteredCount(), ReloadRegistration(), SendDeviceCreated(), OnUnitsFound(), OnDeviceDead() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Perpetuum.StateMachines, StackFSM, Push(), Pop(), Update(), while() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckPvpState(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers, UnequipAmmo, using() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetAll(), Get(), Exists(), Perpetuum.EntityFramework, GetByName(), GetByEid() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetOrLoadParentEntity(), AcceptVisitor(), Ammo, ModifyOptimalRange(), GetParentRobot(), if() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, Stop(), EnqueueLayerUpdates(), CancelLogout(), SendBeamIfVisible(), SendTerrainData(), SendBeam() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByRaceID(), FilterByMissionLevel(), Perpetuum.Items.Templates, GetRandomIndustrialNpc(), if(), GetStarterMaster() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), ArgumentOutOfRangeException(), DrawMissionTargetLog(), DrawEllipseOnPoint(), while(), switch(), SendDrawFunctionFinished() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, HealWallsInRadius(), CreateDeployableItem(), GetWallHealerRadius(), GetWallHealerCycleTime(), Perpetuum.Zones.PlantTools, OnEnterZone(), IsMedicineLeft() (+4 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, RemoveMember(), JoinMember(), Perpetuum.Groups.Gangs, IGangManager, GetGangByMember(), GetGang() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), IsInRange(), Perpetuum, OffsetInDirection(), return(), while(), GetNearestPoint() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, Unit, Perpetuum.Units, return(), ToString(), SetFlag(), HasFlag() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, if(), CreateValidator(), foreach(), ValidateSelectedPoints(), TargetSelectionValidator(), LoadAllValidators() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), Perpetuum.Groups.Corporations, OnLoadFromDb(), ReloadItems(), if(), CorporateHangarFolder (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), if(), HandleRequest(), ChangeAmmo(), Perpetuum.RequestHandlers (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Update(), GetUseResult(), IsInAlarmSwitchRange(), OnUpdate(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), AcceptVisitor() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, foreach(), AddToDictionary(), AppendToPacket(), UpdateIfRelated(), ToString(), ToDebugString(), ToPropertyModifier() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Visit(), AddItemInfo(), AddEntityInfo(), InfoBuilder(), GetEntityDefaults(), catch() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), IsExcluded(), IN(), Perpetuum.Services.RiftSystem, ICustomRiftConfigReader, GetExclusionCategories(), GetDestination() (+4 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), MissionStandingRequirement(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionStandingChange(), MissionReward() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsUnitWithCategoryInRange(), GetUnits(), GetUnitsWithinRange2D(), IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), GetUnitOrThrow(), GetBuildingsDictionaryForCharacter() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), CollectMyMissions(), foreach(), Perpetuum.Services.MissionEngine.Missions, GetConfigMissionsByCategoryAndLevel(), if() (+4 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, DebugDictionary(), DeleteFromDb(), Equals(), ToString(), GetDisplayType(), Perpetuum.Zones.PBS.Connections, InsertToDb() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), if(), catch(), foreach(), Stop(), Map(), InitRelayManager() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, using(), GetConstructionRadius(), catch(), CheckDefinitionRelatedConditionsOrThrow(), Perpetuum.Zones.PBS, OnRemovedFromZone(), OnEnterZone() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, UnregisterMapping(), ReleaseSessionMappings(), Open.Nat, RegisterMapping(), ReleaseAll(), if(), GetExternalIPAsync() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdatePlayerVisibility(), IsDetected(), IsInRangeOf3D(), Perpetuum.Units, IsVisible(), GetVisibility() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToDictionary(), OnFlockNpcCreated(), Perpetuum.Zones.NpcSystem.Presences, RemoveFlock(), LoadFlocks(), CreateFlock() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetFacilityInfo(), GetAdditiveComponent(), return(), RefineQuery(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Update(), QueueItem, Perpetuum.Zones, GetQueueInfoDictionary(), ProcessQueueAsync(), ProcessQueue(), Factory() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithAllDamageTypes(), IDamageBuilder, foreach(), Perpetuum.Modules.Weapons, DamageInfo(), Damage(), CalculateDamages() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), if(), HandleRequest(), UnstackAmount, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, using(), SendWelcomeMailBeginTutorial(), OpenMail(), NewMailCount(), Perpetuum.Services.Mail, MoveToFolder(), ListMails() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToCharacters(), SendToAccount(), SendToCharacter(), SendByCorporationRole(), SendToAll() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ReadAll(), MineralConfiguration, MineralConfigurationReader, Perpetuum.Zones.Terrains.Materials.Minerals, IMineralConfigurationReader, IMineralConfiguration (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Perpetuum.Zones.PBS, NetworkMapVisibility(), OnSave(), PBSTerritorialVisibilityHelper(), Init(), DockingBaseMapVisibility() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), Perpetuum.Zones.PBS.ProductionNodes, IsContributing(), OnEnterZone(), OnUpdate(), GetLevelIncrease(), CreateWarmUpEnergyState() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitLevelTerraformingOperation(), Update(), using(), VisitBlurTerraformingOperation(), switch(), Perpetuum.Zones.Terrains.Terraforming (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, while(), if(), GetCell(), Grid(), GetCells(), GetCellCoordIndex() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), SetRenewRequired(), OnApplyingEffect(), RemoveEffect(), Perpetuum.Modules.EffectModules, if() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildUpsertThreshold(), RawSqlChange(), Perpetuum.AdminTool.EquipmentSets, BuildRenameSet(), BuildInsertMember() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), if(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueManager, GetMostValuableTarget(), Contains() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), GetOrThrow(), return(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), GetLandMineEids() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, valueFactory(), Perpetuum.Data, ToInsertString(), RecordToDictionary(), RecordsToDictionary(), GetValue(), Contains() (+4 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), switch(), Open.Nat.Upnp, IsValidClient(), CreateUdpClients(), IsValidControllerService(), lock() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, if(), ConsumePlasma(), AcceptVisitor(), AddProperty(), OnError(), SetupEffect() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnFlockRemoved(), OnUpdate(), Log(), OnFlockAdded(), CreateAndAddFlocks(), AddFlock() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ServerStart(), if(), Perpetuum.ServerService2, StartServer(), PerpetuumServerService2(), catch() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), GetAll(), GetStandingForCharacter(), IStandingRepository, InsertStandingLog() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, SetRole(), CleanUpHangarAccess(), CleanUpCharacterPBSRoles(), IsAnyRole(), ClearRole(), GetHighestContainerAccess() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, AddProperty(), ActiveModule(), SendModuleStateToPlayer(), SendModuleErrorToPlayer(), GetLineOfSight(), if(), HandleOffensivePVPCheck() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), WriteStandingLog(), ReloadStandingForCharacter(), SetStanding(), IStandingHandler, GetReputationFor() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), PerpetuumException(), CanTransfer(), GetMemberRole(), LogTransaction(), AddMember(), return() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, OnBuild(), CreateFromDictionary(), ModulesFromDictionary(), ItemsFromDictionary(), ItemScoreSum(), Perpetuum.Items.Templates, OnValidate() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, if(), WriteReportByType(), switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawWorstSpotsMap(), DrawEllipseOnPoint() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Perpetuum.Zones.CombatLogs, Expired(), Factory(), if(), Log(), Update() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, LoadFromClone(), if(), foreach(), AddComponent(), HasDuplicateIngredients(), Initialize() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), PerpetuumException(), using(), return(), Perpetuum.Zones.PlantTools, Deploy(), CountNonDiagonalPlants() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), BlobEffectProperty(), ApplyBlobPenalty(), Update(), CalculateValue(), BlobHandler() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Clear(), ToDebugString(), ThreatManager, if(), Remove(), foreach() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, CompositeProcess(), AsTimed(), AsyncProcess(), while(), Perpetuum.Threading.Process, ToCompositeProcess() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), OnTargetScanned(), ScanItems(), Perpetuum.Zones.Scanning.Modules, if(), ContainerScannerModule (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnRemovedFromZone(), Perpetuum.Zones.Teleporting, ToDictionary(), TeleportColumn(), OnEnterZone(), AcceptVisitor() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, IsSearchAddress(), Open.Nat.Pmp, PmpSearcher(), PmpNatDevice(), Discover(), catch() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, RawSqlChange(), foreach(), ComputeDeleteChanges(), if(), Perpetuum.AdminTool.Editing, ComputeChanges() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnDiscardClick(), OnAddStatClick(), EntityDetailView(), OnDeleteEntityClick() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, TryGetMaxHomeRange(), foreach(), GetHashCode(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, CompareTo(), FindNextRoamingPosition() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, TryGet(), SelectById(), Perpetuum.Services.ExtensionService, GetEnumerator(), foreach(), GetAll() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): RobotTemplatesViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), Discard(), OnFilterTextChanged(), ValidateGenxy(), TryAddNew(), RobotTemplatesViewModel() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow(), catch(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, InitializeComponent(), OnCancelClick() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): Module.cs, Unequip(), UpdateProperty(), SimulateRobotPropertyModifiers(), ParentIsPlayer(), GetPropertyModifier(), BuildModuleInfoPacket(), GetPropertyModifiers() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigRepository(), ZoneRiftConfigReader(), ZoneRiftConfig(), Perpetuum.Services.RiftSystem, GetForZone(), GetMaxLevel() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToString(), if(), return(), TierInfo(), ToDictionary(), Perpetuum.EntityFramework (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), Perpetuum.Services.Looting, SplittableLootGenerator(), LootGenerator(), GetInfos(), foreach() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IsMember(), GetAllByCharacter(), IChannelMemberRepository, Insert(), HasMembers(), Update() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, while(), Remove(), OnEffectChanged(), RemoveEffects(), Update(), if(), ContainsToken() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, while(), Update(), ToDictionary(), InsertAndGetIdentity(), Insert(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Perpetuum.Services.Channels, MemberLeft(), TopicChanged(), Log(), ChannelLoggerFactory(), if() (+3 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnRemoveClick(), if(), OnAddClick(), InitializeComponent(), OnReloadClick(), while() (+3 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ComputeRetreatDestination(), ComputeRetreatDistance(), Enter(), Update(), ToAggressorAI(), ShouldStopFleeing(), ToHomeAI() (+3 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ToAggressorAI(), if(), GatheringIndustrialDroneAI(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, UpdateIndustrialTarget() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Delete(), AccountRepository, return(), GetBySteamId(), GetAll(), Insert(), Perpetuum.Accounting (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, Scoop(), SetBandwidthUsage(), SetCommandRobot(), RemoveFromZone(), OnBeforeRemovedFromZone(), OnUpdate(), RemoteChannelDeactivated() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetClosest(), GetStrategy(), CombatTargetSelectionStrategy(), primaryLockSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetWithinOptimal(), TargetRandom() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), Update(), using(), Start(), GetLiveHighwaySegments(), Perpetuum.Zones.PBS, IsPointWithinRange() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, OnSubscribe(), Clear(), if(), foreach(), BeamService(), Remove() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), using(), SendSAPPlayerInfoPacketToPlayer(), SAPPlayerInfo(), if(), BroadcastSAPInfoPacket(), foreach() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), Perpetuum.Zones.PBS.ArmorRepairers, ToDictionary(), PostCoreSubtract(), OnUpdate(), GetDebugInfo(), CreateActiveEnergyState() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, FromDictionary(), CollectEnvironmentData(), CollectBlockingHeight(), ToDictionary(), Perpetuum.Zones.Environments, Position(), SampleEnvironment() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), RelicZoneConfig(), GetTimeSpan(), Perpetuum.Services.Relics, GetZoneRelicConfiguration(), GetZoneConfig() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): Egg.cs, Update(), WaitForSummonersState(), OnSummonSuccess(), Enter(), if(), foreach(), Exit() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToDictionary(), ToString(), Perpetuum, Extension(), if(), FromDbDataRecord() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, foreach(), switch(), SerializeObject(), if(), ConvertIntArray(), ConvertEnumerableStringObject(), ConvertInt() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), NormalizeExtensionBonus(), Perpetuum.Items, ResetToDefaultValue(), Multiply(), AppendToPacket(), Add() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), PlantHarvester(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PerpetuumException(), HarvestPlant() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, AddOwnerIncome(), GetMySitesLog(), foreach(), DoSiegeCorporationSharePayOutAsync(), DoSiegeCorporationSharePayOut(), IntrusionHelper (+3 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, GetIssuerCorporationByCategory(), DeleteFromDb(), ContainerLocator, FromRecord(), Perpetuum.Services.MissionEngine.MissionStructures, ToString(), switch() (+3 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Log, GetLogEventRecords(), LogEventBase(), CorporationTechTreeLogger() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetGangIDByMember(), DeleteMember(), Delete(), GetAll(), Get(), Update(), UpdateMemberRole() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), Start(), RemoveFirstProcess(), foreach(), Perpetuum.Threading.Process, if() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, RawSqlChange(), foreach(), BuildInsertPackageWithItems(), BuildDeletePackageItem(), BuildInsertPackageItem() (+3 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Stop(), Update(), _updater(), Perpetuum.Threading.Process, AddProcess(), foreach() (+3 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), OnHandleMissionEvent(), ToString(), ToDictionary(), ProgressCounter(), HandleMissionEvent(), foreach() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, GetEnumerator(), Get(), Add(), Perpetuum.Units, OnPropertyChanged(), OptionalPropertyCollection (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, return(), if(), InitConnected(), OnRemoveFromGame(), GetStorage(), CheckFacilitySlots(), foreach() (+3 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, if(), for(), FindRelicPosition(), GetNextRelicType(), OutpostRelicManager(), RollNextSpawnTime() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, GetHashCode(), Area(), ComputeDistrict(), FromXY(), Perpetuum.Collections.Spatial, ToArea(), while() (+3 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), GetNeighbours(), if(), ToPosition(), SqrDistance(), Point(), Position() (+2 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, DeleteFromDb(), if(), GetLocalPublicContainer(), PaybackHalfCollateral(), ReturnToLocalPublicContainer(), WriteLog(), TransportAssignment() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, for(), IsWallConditionsMatch(), if(), PlaceConcreteOrThrow(), IsWallAmountMatch(), IsPositionValidForPlantingOrThrow(), PutPlantOrThrow() (+2 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, catch(), if(), MarketCleanUpService(), Perpetuum.Services.MarketEngine, using(), Update() (+2 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), RobotHelper(), Perpetuum.Robots, GetRobot(), GetOrLoadRobotForCharacter(), LoadRobot() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, SetBalance(), OnBalanceUpdating(), AccountWallet(), if(), GetBalance(), PerpetuumException() (+2 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Update(), GetAll(), if(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, foreach() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Perpetuum.AdminTool.Translations, InvalidOperationException(), Load(), RemoveRow(), Save(), TryAddKey(), while() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, IsHostileFor(), AreaBomb, if(), Initialize() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), if(), Perpetuum.Zones.Beams, Start(), BeamBuilder(), Beam() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, RemoveRow(), Perpetuum.AdminTool.NewRobot, Initialize(), HasDuplicates(), foreach(), ExtensionPickItem() (+2 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFacilityInfo(), GetFeeExtensionBonus(), GetSlotExtensionBonus(), GetInsuranceDays(), GetTimeExtensionBonus(), InsuranceQuery(), RealMaxSlotsPerCharacter() (+2 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), GetDefaultValue(), Perpetuum, GetFormula(), if(), IsPublic() (+2 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, IZoneConfigurationReader, Perpetuum.Zones, ToString(), ToDictionary(), GetStorage(), GetAll() (+2 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Perpetuum.Zones, TryDecrypt(), ZoneTicket(), if(), using(), GetCharacterFromEncryptedTicket() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), MarketModifyOrder(), BackgroundProcess(), foreach(), HandleRequest(), catch() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), OnCompletedTransaction(), OnRollbackTransaction(), OnSaveToDb(), OnPropertyChanged(), if(), Entity() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, while(), if(), FileLogger(), catch(), Flush(), Factory() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, TimeoutException(), ReadLock(), Read(), WriteLock(), Write(), Perpetuum.Threading (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Perpetuum, Update(), Delete(), IReadOnlyRepository, IRepository, Get() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), GetFinishedPeriodicMissions(), GetSuccessfullyFinishedMissions(), GetFinishedAndLastMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, if() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), TakeOverCeoRole(), GetExpiredVolunteers(), GetVolunteer(), IVolunteerCEOService (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Profiler, return(), for(), ExecutionTimeOf(), action(), CreateUpdateProfiler() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName(), HandleRequest(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), PerpetuumException() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnLoadFromDb(), GetDebugInfo(), OnInsertToDb(), ExtractWithinRange(), Perpetuum.Zones.PBS.EnergyWell, ToDictionary(), SetOnlineStatus() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), ActiveCoreState(), PBSTurret(), IsHostile(), Enter(), if(), OnUpdate() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnApplyingEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), RemoteSensorBoosterModule(), if(), OnError() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, for(), Remove(), GetNodes(), if(), Perpetuum.Collections.Spatial, QuadTreeNode() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, SpawnRelic(), UpdateRelics(), while(), using(), AddRelicToZone(), DoGetRelicListDictionary(), foreach() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, Perpetuum.Modules, UnitVisibility(), OnError(), ModifyValueByReactorRadiation(), foreach(), AcceptVisitor(), GetDamageBuilder() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, foreach(), LoadAll(), ZoneSector, ToDictionary(), Perpetuum.RequestHandlers, ZoneSectorList() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, OnPropertyChanged(), EntityDefaultSnapshot, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), Perpetuum.AdminTool.Entities, ApplySnapshot() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, Open.Nat.Pmp, catch(), GetAllMappingsAsync(), GetExternalIPAsync(), GetSpecificMappingAsync(), ToString(), RegisterMapping() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Perpetuum.AdminTool.NewItem, HasDuplicateConfigColumns(), if(), Initialize(), LoadFromClone(), foreach() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): Item.cs, if(), CanStackTo(), GetBasePropertyModifier(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), AddPropertiesToDictionary(), Unstack() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Perpetuum.Players, Stop(), ProcessQueue(), Start(), IsUpdateValid(), foreach() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, OnSpawning(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), CheckReinforcements(), CheckState(), FindSpawnPosition(), ExpireWave() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), SendNodeUpdate(), SetToDeconstruct(), OnOnlineStatusChanged(), if(), ForceDeconstruct(), OnConstructionLevelChanged() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToDictionary(), CreateFromDataRecord(), Extension(), Perpetuum.Services.TechTree, GetHashCode(), GetEnablerExtension(), Traverse() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), Perpetuum.AdminTool.Entities, IsSet(), foreach(), Describe(), Bit() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, IsHostileFor(), catch(), foreach(), using(), Perpetuum.Zones.RemoteControl, OnUpdate(), SetTurretType() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, while(), ToIntArray(), ToLong(), RobotTemplateEditorRepository(), LoadAllAsync(), Perpetuum.AdminTool.Templates (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), Perpetuum.Zones.Teleporting, in(), TeleportDescriptionRepository(), UpdateActive(), GetAll() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Delete(), GetAll(), Insert() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Update(), Perpetuum.Services.Sparks.Teleports, Insert(), GetAllByDockingBase(), Get(), Delete(), GetAll() (+2 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, SparkActivator(), Perpetuum.Services.MarketEngine, PerpetuumException(), ExtensionPointActivator(), Activate(), CreditActivator() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), if(), GetWallet(), Perpetuum.Accounting.Characters, SubtractFromWallet(), TransferCredit() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForArtifact(), GenerateFakeInfoForFetch(), GenerateFakeInfoByChoosenPosition(), if(), GenerateFakeInfoWithSearchOriginAndRandom(), PickClosestTerminalForProduction() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, foreach(), BuildReinforcePacket(), GetRandomModifier(), CalculateTime(), if() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), for(), AppendGuid(), AppendInt(), BinaryStream(), AppendByteArray(), AppendLong() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, OnMessageReceived(), AttachListener(), Log(), foreach(), Stop(), Update(), Start() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, UpdateRelatedProperties(), InitProperties(), CheckCpuForModule(), BuildPropertiesDictionary(), CamouflageBonus(), CamouflageUpdate() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, if(), AddProperty(), UpdateProperty() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), fixed(), GetValue(), GetArea(), Perpetuum.Zones.Terrains, if(), CopyAreaToByteArray() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantRule(), foreach(), GetPlantInfoForClient(), for(), if(), Perpetuum.Zones.Terrains.Materials.Plants (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetOriginalDefinitionFromPrototype(), GetProductionDuration(), GetItemReserchLevelByCalibrationProgram(), GetPrototypePair(), IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, IsItemResearchable() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnFirstLoaded(), InitializeComponent(), EquipmentSetsView(), OnAddThresholdClick(), OnAddMemberClick(), if() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Decrypt(), Crypt(), Rc4(), Perpetuum, lock(), Rc4InitializeByte() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, BuildPath(), while(), UpdatePrimaryTarget(), UpdateHostiles(), SetPrimaryUpdateDelay(), if(), CombatAI() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, foreach(), AffectedTile(), EnqueueTerraformingOperation(), DequeueTerraformingOperations(), TerraformHandler(), while(), ProcessAffectedPositions() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, OnPropertyChanged(), OnIsQueuedChanged(), CreateNew(), ApplySnapshot(), RobotTemplateSnapshot, RobotTemplateRow() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, foreach(), for(), Clear(), SetRadiusOnTeleports(), ZoneCreateTerraformLimit, HandleRequest() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, SetGang(), Perpetuum.Zones, Enter(), IZone, GetUnit(), GetPlayer() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, InitializeComponent(), Close(), catch(), OnLogoutClick(), OnOpenSettingsClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), OnReceived(), if(), Disconnect(), OnProcessReceivedRawData(), catch(), OnHandleSocketException() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, WeatherService(), Load(), StrongholdPlayerStateManager(), if(), WeatherEventListener(), Perpetuum.Bootstrapper.Modules (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, DeleteArtifactsByMissionGuid(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), GetArtifactInfo(), GetArtifacts() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), AuthorizedCorpOfficers(), IsDeconstructAllowed(), foreach(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases, SetDeconstructionRight() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ToDictionary(), RemoveBonus(), MissionBonusCollector, AddBonus(), ActiveBonuses(), foreach() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), if(), GetDecalibratedEfficiencies(), LoadByProductionId(), CreateFromRecord(), IsActive(), SetRounds() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, foreach(), AddModPropertyRow(), AddAggModRow(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, CreateFromProgressUpdate(), LoadZoneTargets(), GetRunningMissionsSql(), Init(), Perpetuum.Services.MissionEngine.Missions, SetCurrentTargetOrder(), foreach() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, OnTick(), CorporationEffect, if(), GetTargets(), OnRemoved(), SetupEffect() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): SeasonObjectiveRow.cs, SeasonObjectiveRow.cs, if(), RefreshAvailableMaterials(), OnPropertyChanged(), OnTargetDefinitionIdChanged(), Perpetuum.AdminTool.Seasons, OnActivityTypeChanged() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnFlockAdded(), OnUpdate(), OnSpawned(), OnFlockAllMembersDead(), foreach(), ResetDynamicDespawnTimer() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnCategoryTreeSelectedItemChanged(), EntitiesView(), OnApplyCategoryClick(), InitializeComponent(), Perpetuum.AdminTool.Views, while(), OnReloadClick() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, AddChild(), VisitAmmo(), GetAmmo(), UnequipAmmoToContainer(), Perpetuum.Modules, ConsumeAmmo(), InitAmmo() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentByDefinitionAndPosition(), BlockingInfo(), DrawBlockingByDefinition(), CleanEnvironmentByUnit(), CleanBlockingByDefinition(), Perpetuum.Zones, ZoneExtensions (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, catch(), using(), if(), TradeAccept(), Perpetuum.RequestHandlers.Trades, lock() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Perpetuum.Services.Relay, Build(), if(), Factory(), ConfigOnlyAllowAdmins(), ToDictionary() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems(), HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonLeaderboardReward, SeasonCharacterPoints, SeasonActivityRate, SeasonPackageItem, SeasonTier, SeasonObjective (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), CharacterFittingPresetRepository(), CorporationFittingPresetRepository() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnAllMembersDead(), OnNpcCreated(), LootGenerator(), RemoveMember(), Log(), AddMember(), Flock() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), using(), CreateTransactionAsync(), DbQueryFactory(), Query(), Perpetuum.Data (+2 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), GetResearchLevelByDefinition(), ResearchKit(), IsMatchingWithItem() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReferenceEquals(), SetActivePresence(), ToString(), NpcReinforcementWave(), IsActivePresence() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, Perpetuum.Services.ItemShop, EntriesToDictionary(), CreateItemShopEntryFromRecord(), GetEntry(), IsInOperationRange(), foreach(), ItemShopEntry() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, GetTimeRemained(), EndEvent(), GetBonus(), Start(), Stop(), Update(), SetEvent() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), PowerGridProperty(), if(), SimulateFitting(), CpuProperty(), AddProperty(), CalculateValue() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, PerpetuumException(), Perpetuum, foreach(), Create(), if(), ToString() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, SpawnAllMembers(), GetFlock(), MembersCount(), GetFlockOrThrow(), GetMembers(), Perpetuum.Zones.NpcSystem.Flocks (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, GenerateRareMaterials(), RareMaterialHandler(), foreach(), if(), Perpetuum.Zones.Terrains.Materials, CreateFromDbDataRecord() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, Perpetuum.Accounting.Characters, switch(), SetBalance(), GetBalance(), CharacterWallet(), OnCommited() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, HasFlags(), Equals(), ClearAllConcrete(), SetFlags(), return(), TerrainControlInfo (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdatePlayerVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.NpcSystem, OnUnitVisibilityUpdated(), switch(), SelectOptimalLockTargetFor(), OnUnitEffectChanged() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, if(), AuthOutcome, catch(), ToSha1(), Perpetuum.AdminTool.Data, AuthenticateAsync() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, using(), if(), foreach(), ContainerFinder(), ContainerMover (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), OnMineralScanned(), foreach(), if(), BuildScanOneTileResultPacket(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, if(), LoggerCache(), Perpetuum.Bootstrapper.Modules, LoggersModule, Load(), return() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): SeasonDetailViewModel.cs, ScoringModeOption(), OnPropertyChanged(), ObjectiveFilterOption(), if(), ActivityTypeOption(), foreach(), BuildMaterialLists() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, ChatEcho(), DirectMessenger(), NpcChatEcho(), using(), if(), Perpetuum.Services.EventServices (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, ClearConcreteCircle(), action(), foreach(), SetConcreteCircle(), CreateGarden(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), RedeemDone(), Redeem(), GoodiePackHandler(), CreateFromRecord(), foreach(), for() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileStrongholdTeleport(), GetTeleportDescription(), GetTeleport(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), CreateTeleportStrategy() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, RunAction(), AddNode(), GetNodesByArea(), foreach(), GenerateNewNode(), if(), TryGetNode() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, CreateSuccessBeam(), AcceptVisitor(), CanUseAndCheckError(), SimpleSwitch, Perpetuum.Services.MissionEngine.MissionStructures, if() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), using(), MarketAddCategory(), foreach(), HandleRequest(), if() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), if(), IsBeamPublic(), MissionStructure() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), if(), ComputeBulkChanges() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, BuildInsert(), BuildDelete(), ComputeBulkChanges(), if(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), HandleRequest(), if(), PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, LoadPlayerAndSendReply(), SendReplyCommand(), Perpetuum.Zones, GetQueueInfoDictionary(), RemovePlayer(), IZoneEnterQueueService (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, GetProperties(), CreateEffect(), EccmModule(), UpdateAllProperties(), Perpetuum.Modules.EffectModules, OnAction() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, foreach(), if(), OnMineralScanned(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners, Visit() (+1 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, EffectToken(), if(), GetHashCode(), NewToken(), ToString(), Perpetuum.Zones.Effects (+1 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, MappingException(), DeletePortMapAsync(), if(), InternalCreatePortMapAsync(), CreatePortMapAsync(), CreatePortMapListen(), while() (+1 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, CoveringAI(), BuildPath(), while(), UpdateMovement(), WriteLog(), if(), PruneInactiveHostiles() (+1 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), Perpetuum.Modules, OnRepair(), OnError(), AcceptVisitor(), OnAction() (+1 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, DeleteMember(), GetGangIDByMember(), IGangRepository, UpdateLeader(), Perpetuum.Groups.Gangs, InsertMember() (+1 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSActiveObjectAction(), GetDebugInfo(), AcceptVisitor(), if(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, if(), Create(), return(), ToDictionary(), Perpetuum.Zones.Scanning.Results, ToScanResult() (+1 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.PBS, PBSMakeConnection, if() (+1 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), if(), SendStandingDataChangedToHosts(), OnStandingUpdated(), foreach(), GetOrAddStandingHolder(), StandingHandler() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), DynamicArtifactInfo(), ArtifactInfo(), Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), ToString() (+1 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.22
Nodes (9): Gate.cs, using(), UseGateWithCharacter(), if(), for(), HasAccess(), Gate(), DeleteAndCleanUp() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, EffectTargetSelector(), AuraEffect, GetTargets(), ToString(), Perpetuum.Zones.Effects, OnRemoved(), OnTick() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionLiveComponent, Perpetuum.Services.ProductionEngine, IsSkipped(), ProductionComponent(), EffectiveAmount(), ToDictionary() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.22
Nodes (9): DbQuery.cs, ExecuteNonQuery(), DbConnectionFactory(), CommandText(), SetParameters(), using(), return(), Perpetuum.Data (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), while(), RefreshTemplatesAsync(), LookupCache, Perpetuum.AdminTool.Common, foreach() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Start(), MarketAutoOrdersManager, ConsolidateStatistics(), Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), ConsolidateStatisticsAsync(), Update() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, Perpetuum.RequestHandlers, CreateItemRequestHandler(), CreateItem(), if(), GetTargetContainer(), HandleRequest() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, GetOrThrow(), AcceptVisitor(), CreateWithRandomEID(), PublicContainer, return(), Perpetuum.Containers (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfosDictionary(), foreach(), GetEffectDefaultModifiers(), GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectInfo() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), Perpetuum.Services.Relay, Stop(), Start(), RefreshQueue(), foreach(), catch() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRefineryEnablerNode, PBSResearchLabEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRepairEnablerNode, PBSReprocessEnablerNode, PBSPrototyperEnablerNode, PBSMillEnablerNode (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, CheckTutorialMissions(), IsConfigMissionAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), IsRandomMissionAvailable(), IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Perpetuum.Services.ProductionEngine, ReprocessSession(), WriteSessionToSql(), GetQueryDictionary(), foreach(), Factory() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), if(), Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), OnLoaded() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, foreach(), catch(), AdministerDelivery(), PrepareDeliverOneAssignment(), using(), SendCommandWithTransportAssignmentsAndContainer(), TransportAssignment() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), ToDictionary(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), Get(), if() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, if(), BuildInsert(), foreach() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Initialize(), AcceptVisitor(), Perpetuum.Items.Ammos, ModifyDroneDamage(), ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), Update(), SetValue(), OnAfterPropertyChanging(), NullProperty(), CalculateValue(), if() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, IPAddresses(), UnicastAddresses(), IPAddressesProvider, ipExtractor(), Open.Nat.Utils, GatewayAddresses() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, foreach(), Get(), Init(), GetAll(), CreateRobotTemplateRelationFromRecord() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, if(), HandleRequest(), return(), Perpetuum.RequestHandlers.Zone, ZoneSmooth, CalculateBufferOffset() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), Perpetuum.Zones.NpcSystem.SapAttackers, SetActivePresence(), ReferenceEquals(), IsActivePresence(), SapAttackerPresence() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService, GetAllSchoolExtensions(), foreach(), GetAllMajorExtensions(), GetAllCorporationExtensions() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), GetRelicListDictionary(), Start(), Stop(), Perpetuum.Services.Relics, Update() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), RemoveSelectedStat(), Discard(), Perpetuum.AdminTool.ViewModels, EnqueueDelete(), EntityDetailViewModel(), OnRowChanged() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, CreateLoots(), ArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners, foreach(), SpawnNpcs(), Scan() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), TerrainsModule, switch(), foreach(), ArgumentOutOfRangeException() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), if(), OnCancelClick(), CategoryFlagsPickerWindow(), InitializeComponent(), OnDoubleClick() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Delete(), GetAll(), Perpetuum.Services.Channels, Insert(), ChannelRepository(), Update() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, Prepare(), ProcessAreaHelper(), return(), if(), VisitTerraformingOperation(), DoTerraform(), AcceptVisitor() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Initialize(), foreach(), HasDuplicateFields(), AddRow(), RemoveRow(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, if(), CreateReportData(), foreach(), CombatLogSaver(), Perpetuum.Zones.CombatLogs, SaveParticipantsToDb() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, CanRefreshNow(), AutoMarketViewModel(), LoadAsync(), RefreshNow(), OnIsRefreshingChanged(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), switch(), CombatSummary(), Factory(), HandleCombatEvent(), if() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, RawSqlChange(), foreach(), FormatConfigValue(), if(), Perpetuum.AdminTool.NewItem, Build() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, LoadAsync(), if(), catch(), AutoMarketConfigViewModel() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), EntityDynamicProperties, Remove(), Perpetuum.EntityFramework, Set(), return(), Clear() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, if(), RefreshOriginalFromCurrent(), SeasonSnapshot, SeasonRow(), Perpetuum.AdminTool.Seasons, CreateNew() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), Perpetuum.AdminTool.Seasons, if(), OnActivityTypeChanged(), GetEffectiveRateLabel(), OnPointsPerUnitChanged() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), foreach(), CoinQuantity(), IsExistingIndex(), LoadIssuer(), Perpetuum.Services.MissionEngine.Missions, AcceptVisitor() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), CheckDeploymentAndThrow(), ApplyEffect(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone(), SetDespawnTime(), OnUpdate() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, WriteLog(), Perpetuum.Services.TechTree, values(), GetLogEventRecords(), GetAll(), CreateLogEventFromRecord() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, Perpetuum.GenXY, ToDictionary(), ToString(), string(), GetHashCode(), FromDictionary(), FromObject() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, TradeService, lock(), ClearTrade(), AddTrade(), GetTrade() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, IRelicLoot, Perpetuum.Services.Relics, GetRelicLoots(), CreateRelicLootFromRecord(), GenerateLoot(), foreach() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), Update(), IsPassed(), action(), if(), IntervalTimer() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), if(), foreach(), OnShowPackagesChanged(), Perpetuum.AdminTool.ViewModels, OnIsInDetailChanged(), ShowSeasons() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, AsyncProcess(), Perpetuum.Threading.Process, Stop(), Update(), if(), while() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, foreach(), DeleteAll(), ToDictionary(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplicationsByCharacter() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): Lock.cs, switch(), Update(), Start(), Lock(), AcceptVisitor(), LockEventHandler(), Perpetuum.Zones.Locking.Locks (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, Perpetuum.RequestHandlers.Zone, foreach(), catch(), HandleRequest(), if(), ZonePBSFixOrphaned (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Perpetuum.Services.Channels, Ban(), IChannelBanRepository, IsBanned(), GetBannedCharacters(), UnBanAll() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, RefreshAll(), foreach(), Enter(), PBSHighwayNode(), ActiveEnergyState(), if(), EnergyStateFactory() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), LoadAllianceInfo(), if(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), ApplyEffect(), foreach(), CheckDeploymentAndThrow(), GetTargetUnits(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, Visit(), ItemEnablerExtensionChecker(), CheckItemEnablerExtensions(), CheckExtensions(), Check() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), if(), Perpetuum.Zones.NpcSystem.AI, IdleAI(), Enter(), ToAggressorAI() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): Mission.cs, switch(), LoadIssuer(), GenerateMissionFromRecord(), InitIssuer(), if(), ArgumentOutOfRangeException(), GetSlimInfo() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), PBSStandingController(), AddStandingInfoToDictonary(), IStandingController, IHaveStandingLimit, if() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), OnError(), IEventProcessor, OnNext(), OnCompleted() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), while(), RunSupportModules(), foreach(), UpdateMovement(), SupportAI(), if() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), NpcDeathLogEvent, Perpetuum.Players, Write(), PlayerDeathLogger(), if() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), Perpetuum.Zones.LandMines, OnUnitsFound(), IsInRangeOf3D(), AcceptVisitor(), LandMine, GetNoticedUnits() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository(), GetAll(), Get(), NotImplementedException(), Perpetuum.Accounting.Characters, Remove() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), foreach(), DeleteRegisteredMembers(), Perpetuum.Zones.ProximityProbes, GetRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), TransactionLogEventBuilder, SetCreditChange(), SetTransactionType(), Perpetuum.Common.Loggers.Transaction, Build(), SetCreditBalance() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, CreateFrom(), ModuleInfo(), Perpetuum.Robots.Fitting, ToDictionary(), ToGenxyString(), FittingPreset() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetData(), if(), SetCommand(), MessageBuilder(), ToCorporation(), WithError(), ToCharacters() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), Perpetuum.Services.Channels, UnBanAll(), GetBannedCharacters(), ChannelBanRepository, Ban() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), RemoveFriend(), GetFriendSocialState(), Perpetuum.Services.Social, ICharacterSocial, GetFriends() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, Perpetuum.Zones, Bitmap(), CreatePassableBitmap(), if(), CreateBitmap(), SaveBitmapHelper() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Vector2(), TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), DirectionTo(), DistanceFalloff(), Perpetuum, DirectionToVector() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, CalculateValue(), ApplyEffectModifiers(), CheckAccuracy(), AcceptVisitor(), GetDamageBuilder(), UpdateProperty() (+1 more)

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, EntitiesModule, Load(), Perpetuum.Bootstrapper.Modules, InitItems(), NamedParameter(), foreach()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnSaveClick(), while(), OnReloadClick(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ShoundRenew(), IsExpired(), switch(), ToString(), Open.Nat, Equals(), GetHashCode()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsApproximatelyEqual(), if(), IsZero(), return(), IsInRange(), Mix(), Clamp()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, public(), if(), return(), Upsert(), Perpetuum.Services.EventServices, DiscordPinStateRepository

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAll(), Get(), GetAllByAccount(), Perpetuum.Accounting.Characters, CreateCharacterProfileFromRecord(), CharacterProfileRepository

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository, GetAll(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), Add()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, for(), return(), while(), IsNullOrEmpty(), default(), action()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), GetPlayersInSAPRange(), IncrementPlayerScore(), OnUpdate(), AppendTopScoresToPacket(), Perpetuum.Zones.Intrusion, AppendPlayerTopScoresToPacket()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, ApplySetEffect(), foreach(), Perpetuum.Robots.EquipmentSets, if(), Update(), SetBonusEffectApplicator

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, KillingBlowEventArgs, DemobilizerEventArgs, Perpetuum.Zones.DamageProcessors, CombatEventArgs, DamageTakenEventArgs

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), Undock, CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Perpetuum.RequestHandlers, if()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), _action(), if(), Perpetuum.Timers, Update(), CreateWithRandom()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), if(), UpdatePositionById(), MissionLocation(), PerpetuumException(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Perpetuum.Containers, return(), Create(), InfiniteBoxContainer, if(), AcceptVisitor()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeBegin(), Perpetuum.RequestHandlers.Trades, if()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), if(), SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, Execute(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, GenerateMineralNode(), if(), VisitGravelLayer()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetupEffect(), while(), SetRenewRequired(), switch(), Unequip(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToPacket(), ToDictionary(), ToString(), ToItem()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, Start(), AcceptSocketCallback(), catch(), if(), ListenerHelper()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), NpcLootView(), while(), OnSaveClick(), OnAddClick(), InitializeComponent()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), RobotTemplateRelationRow(), ApplySnapshot(), CreateNew()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorDelete, using(), HandleRequest(), PerpetuumException(), if()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, Perpetuum.Containers.SystemContainers, return(), SystemContainer(), AcceptVisitor(), if(), GetByName()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, SetRelatedExtensions(), Perpetuum.Services.Sparks, foreach(), DeleteRelatedExtensions()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, Perpetuum.Services.Social, SetFriendSocialState(), ToDictionary(), RemoveFriend(), GetFriendSocialState(), foreach(), GetFriends()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, foreach(), GetAll(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetDestinationZones()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), NpcLootRow(), NpcLootSnapshot, Perpetuum.AdminTool.Loot, CreateNew(), ApplySnapshot()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, CreateNew(), FlockRow(), Perpetuum.AdminTool.Npc, ApplySnapshot(), FlockSnapshot, RefreshOriginalFromCurrent()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule, OnTargetScanned(), if(), BuildScanResultPacket(), foreach()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, while(), ToDictionary(), if(), PlantPhase, IsBlocking(), GetNextState()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), PresenceRow(), Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), ApplySnapshot(), PresenceSnapshot

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks, if(), using()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), if(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, if(), ExtensionBonus(), ToDictionary(), Perpetuum.Services.ExtensionService, GetHashCode(), Equals()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetEnablerExtensions(), GetExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetRobotComponentExtensionBonus(), GetCharacterDefaultExtensions()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, ConvertBack(), Convert(), if()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): Coin.cs, CreateTMCoin(), if(), PerpetuumException(), Perpetuum.Services.ItemShop, RemoveFromContainer(), CreateASICoin(), AddInfoToDictionary()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, LoadPlantRulesWithOverrides(), LoadRuleByName(), if(), PlantRuleLoader(), foreach()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), OpenSettings(), Perpetuum.AdminTool.ViewModels, LoginAsync(), switch(), LoginViewModel()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Save(), var(), Perpetuum.AdminTool.ViewModels, TestAsync(), BuildSnapshot(), ConnectionSettingsViewModel()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), if(), SetValue(), Perpetuum.Zones.Terrains, return(), OnAltitudeAreaUpdated(), CalculateSlope()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, LogEventFormatter(), GetHistory(), MarketTaxChangeLogger(), Log(), Perpetuum.Services.MarketEngine, Format()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), if(), Update(), foreach(), WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, foreach(), using(), if(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionRevert

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), using(), CreateCorporationHangarStorage(), HandleRequest()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckFieldTerminalRange(), HandleRequest(), using(), CheckContainerType(), StackItems, Perpetuum.RequestHandlers.Zone.Containers

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, if(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting, IsValid(), GetRandomTargetPosition()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, if(), Factory(), DoTeleportAsync(), catch(), TeleportWithinZone()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, if(), WeightInfo(), Perpetuum.Items, PickRandomItem(), LotteryItem(), AcceptVisitor()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), FittingPresetApply(), if(), foreach()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), PerpetuumException(), ResetMyDictionary(), if(), SetTargetPosition_ConfigTarget(), switch(), CheckTargetConsistency()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Delete(), NpcSafeSpawnPointsRepository(), Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetComponentsFromRunningTargets(), OnInsertToDb(), ToString(), SetTargetDefinition(), ToDictionary(), CollectComponentsFromIndustrialMissions()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), Stop(), using(), Perpetuum.Accounting, Update(), Start(), foreach()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, if(), Perpetuum.RequestHandlers.Corporations, using(), PerpetuumException(), HandleRequest(), CorporationVoteCast

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, MissionTargetRewardCalculator(), PayReward(), PayAsMineral(), Log(), PayQuantityAndReward(), PayAsArtifact(), if()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), if(), DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), AddKeys()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, GateSetName, using(), HandleRequest(), PerpetuumException(), if()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets, if(), EquipmentSetBonusCalculator(), foreach(), Compute()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), while(), PresenceRepository(), PresenceLoad, LoadAllAsync()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, LoadAll(), Update(), OnPresenceExpired(), _presenceFactory(), Factory(), GetPresences()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), TargetBlinderModule(), SetupEffect(), if(), AddProperty()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Load(), TryAddKey(), Perpetuum.AdminTool.ViewModels, TryAddLanguage(), RemoveSelected(), TranslationsViewModel(), Save()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), using(), KioskSubmitItem, if(), HandleRequest()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), AddSetThresholdWindow()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, ProductionCostReader(), GetProductionCostModByED(), ProductionCost, IProductionCostReader, GetProductionCostByED()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Disconnect(), Send(), Perpetuum.Network, TcpConnectionEventHandler(), Receive()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), PerpetuumException(), EndResearch(), CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit(), return(), CalculateFinalResearchTimeSeconds()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToString(), HasRole(), ToDictionary(), WithRole(), Perpetuum.Services.Channels, ChannelMember()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, HandleRequest(), if(), MineralScanResultMove, using(), foreach(), Perpetuum.RequestHandlers

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), SelectRandomDirection(), Start(), RandomMovement(), Update()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, foreach(), OnPropertyChanged(), GetTargetUnits(), OnApplyEffect(), CollectCoreConsumption()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), MissionSpotStat(), MissionSpot(), if(), GetRandomPointSpotsFromTargets(), foreach()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialExtensionBonus(), GetMaterialMultiplier(), return(), Perpetuum.Services.ProductionEngine.Facilities, GetFacilityInfo(), foreach(), GetAdditiveComponent()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Get(), GetAll(), if(), RobotTemplateReader, CreateRobotTemplateFromRecord(), Perpetuum.Items.Templates

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), using(), if(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), GetAll(), InterzonePresenceConfigReader, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, UpdateLoop(), while(), Perpetuum.Threading.Process, Start(), Stop(), RemoveProcess(), AddProcess()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactLoots(), GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), if(), CreateArtifactFromRecord()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, Perpetuum.Modules, DoHarvesting(), RemoteControlledHarvesterModule(), OnAction(), if(), AcceptVisitor()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), TryDequeue(), Perpetuum.Collections, Enqueue(), PriorityQueue(), if()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, if(), Perpetuum.RequestHandlers, RedeemableItemRedeem(), foreach(), HandleRequest(), using()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, if(), HandleRequest(), foreach(), using(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Get(), IsItemTrashed(), return(), MoveToTrash(), Perpetuum.Containers.SystemContainers, Trashcan

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Get(), Update(), Insert(), NotImplementedException(), Perpetuum.Groups.Corporations, Delete(), CreateVolunteerCEOFromRecord()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, GetAll(), CreateMtProductFromRecord(), if(), MtProductRepository, Perpetuum.Accounting, Get()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), DeleteInsurance(), SendInsuranceListToCharacter(), IsInsured(), return(), if(), DeleteAndInform()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, if(), OnUpdate(), Perpetuum.Zones.Intrusion, ResetDecayTimer(), DoDecay(), OutpostDecay()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), DockAll(), foreach(), catch()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, GangLeave(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Perpetuum.Zones.NpcSystem.AI, SelectPrimaryTarget(), ToActiveAI(), Update(), Exit(), AttackHostile(), Enter()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, NotImplementedException(), GetAll(), Perpetuum, Remove(), Get(), CachedReadOnlyRepository()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), Perpetuum.Zones.Effects, Update(), EffectEventHandler(), EffectFactory(), AppendToStream(), ApplyTo()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), EnergyDispersionModule(), Perpetuum.Modules, EnergyDispersionEventArgs(), ModifyValueByReactorRadiation(), AddProperty()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): Robot.cs, CheckEnergySystemAndThrowIfFailed(), InitComponents(), ResetTimer(), if(), GetRobotComponent(), StopAllModules(), foreach()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Update(), PerpetuumException(), Insert(), Perpetuum.Zones.NpcSystem.Flocks, foreach(), Get()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, MixValues(), RampSample, ZoneDrawRamp, using()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, LoadFromClone(), BasicPanelViewModel(), SuggestDescriptionToken(), OnDefinitionNameChanged(), SuggestName(), Perpetuum.AdminTool.NewItem, OnCategoryFlagsChanged()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), if(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, GetAll(), CreatePresenceConfigurationFromRecord()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddEnablerExtension(), AddTechTreeRow(), Initialize(), Perpetuum.AdminTool.NewItem, var(), AddResearchCost(), LoadFromClone()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleport(), TeleportToAnotherZone(), if(), Factory(), Perpetuum.Zones.Teleporting.Strategies, DoTeleportAsync()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), AddLanguageWindow()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, DecorDescription, GetHomogeneousPosition(), ToDictionary(), FindQuaternionRotationAndMirror(), Perpetuum.Zones.Decors, GetServerPosition(), FindQuaternionRotation()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), HandleRequest(), ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone, for()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, while(), using(), StartMission(), StartAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), if(), NPCBaseGrowthState(), NPCBaseSpawnState(), GrowSpawnState(), GrowthState(), for()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, Perpetuum.Services.Insurance, ToString(), InsurancePayOut(), PayOut(), InsuranceDescription, if()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, BuildFilteredList(), GetTierLabel(), Perpetuum.AdminTool.Packages, return(), while(), MatchesAnyRoot(), CategoryFlagsMask()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, if(), Perpetuum.Zones.ZoneEntityRepositories, catch(), GetAll(), CreateUnit(), ZoneUnitReader()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Perpetuum.Groups.Corporations.Loggers, GetHistory(), SetMemberRole(), Factory(), WriteLogEventToDb(), CorporationLogger()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll(), Update(), Delete(), IMineralNodeRepository

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, SubAmount(), CentralBank, Update(), ICentralBank, AddAmount()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), Perpetuum.Groups.Corporations, catch(), using(), ClearVolunteer(), TakeOverCeoRole(), AddVolunteer()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), IRoamingPresence, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), RoamingPresence(), Log()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), foreach(), IsRobotAllowed(), EquipModule(), return(), InitModules(), ChangeModule()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, GetGenerators(), Generate(), ILootGenerator, ISplittableLootGenerator, GetInfos(), Perpetuum.Services.Looting

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, HandleRequest(), if(), Sender(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Update(), TimeTracker(), Reset(), ToString(), Extend()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, CreateArtifactScanner(), BuildScanArtifactResultPacket(), using(), foreach(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, lock(), SendReplyCommand(), OnQueueChanged(), while(), LoadPlayerAndSendReply(), ZoneEnterQueueService(), if()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), GetCurrentWeather(), IWeatherService, Perpetuum.Zones, Perpetuum.Services.Weather

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), Stop(), foreach(), Update(), InterzonePresenceManager()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, LoadAsync(), Remove(), Perpetuum.AdminTool.ViewModels, QueueSave(), AddItem(), catch(), AutoMarketTradeListViewModel()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views, foreach(), InitializeComponent(), AddPresenceRowWindow()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, Perpetuum.RequestHandlers.Gangs, if(), GangSetRole(), PerpetuumException(), using(), HandleRequest()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), GetAll(), IChannelRepository, Update(), Delete(), Perpetuum.Services.Channels

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, if(), Visit(), Update()

### Community 604 - "Entity (Community 604)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Start(), TimeKeeper(), Reset(), Update(), Perpetuum.Timers

### Community 603 - "Entity (Community 603)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithDamage(), WithOptimalRange(), WithSourcePosition(), WithExplosionRadius(), WithFalloff(), WithAttacker(), if()

### Community 608 - "Entity (Community 608)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAnyPrivilegeSet(), IsAny(), return(), Perpetuum, switch(), IsAdminOrGm()

### Community 607 - "Entity (Community 607)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), catch(), Perpetuum.Server, DisplayException(), if(), foreach()

### Community 605 - "Entity (Community 605)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GetNextArtifactType(), GenerateArtifacts(), HasArtifacts(), Perpetuum.Zones.Artifacts.Generators, while(), foreach(), FindArtifactPosition()

### Community 606 - "Entity (Community 606)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), CalculateValue(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties, if(), switch()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), Load(), NpcsModule, Perpetuum.Bootstrapper.Modules, if(), return()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangSetLeader()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views, foreach(), OnCancelClick(), AddFlockRowWindow()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, InitializeComponent(), if(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddAutoMarketItemWindow()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetPrimaryUpdateDelay(), CombatDroneAI(), while(), UpdatePrimaryTarget(), SetLock(), if(), BuildPath()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, if(), BuildAndAddToZone(), Perpetuum.Services.Relics, PopRelic(), SetOutpost(), SAPRelic

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), SessionCountWriter(), Perpetuum.Services.Sessions, WriteSessionCountToDb(), Update(), Start()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByCharacter(), GetByAccount(), OnSessionAdded(), if(), SessionManager(), Stop(), Add()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, CheckArguments(), foreach(), ToString(), Perpetuum, if(), Command()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), GetUseResult(), CreateInteractionBeam(), CheckErrorAndOmitSwitchActive(), Perpetuum.Services.MissionEngine.MissionStructures, MissionSwitch(), CanUseAndCheckError()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, CommandsModule, Load(), foreach(), typeof(), Perpetuum.Bootstrapper.Modules, GetCommands()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, if(), ItemShopBuy, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), using()

### Community 601 - "Entity (Community 601)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, if(), Perpetuum.RequestHandlers.Markets, ActivityEvent(), HandleRequest(), MarketBuyItem(), using()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), AppendTopScoresToPacket(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion, AppendPlayerTopScoresToPacket(), ActiveHackingSAP()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, OnFinishOrNextClick(), SeasonWizardWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, if(), Close()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), while(), RandomPassablePositionFinder(), if(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), if(), SearchForMissionOwnerAndSubmitKill(), SetEP(), Npc(), IsHostile(), EnqueueKill()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, FlushCache(), Perpetuum.Groups.Corporations, ToDictionary(), LoadCorporateInfo(), RemoveFromCache(), GetAnyInfoDictionary(), Get()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZonePutPlant, PerpetuumException(), if()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, Perpetuum.Robots, AddItem(), SendUpdateToOwnerAsync(), RelocateItem(), ReloadItems(), RobotInventory, AcceptVisitor()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), foreach(), RenewMappings(), RenewMapping(), CreatePortMapAsync(), DeletePortMapAsync(), catch()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, LogsToDictionary(), SaveToDb(), Perpetuum.Containers, in(), and(), ContainerLogEntry, ClearLog()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), GameTimeInfo(), if(), FromCurrentTime(), Perpetuum.Services.Daytime, GetDayState()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Describe(), Entry(), if(), foreach(), CategoryFlagsCatalog()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, if(), Perpetuum.Services.ExtensionService, Get(), Clear(), Remove(), CharacterExtensions()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, AcceptVisitor(), CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), LimitedCapacityContainer, Perpetuum.Containers, PerpetuumException(), AddItem()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), VisitTeleport(), ValidatePlayer(), TeleportPlayerValidator(), VisitMobileTeleport(), switch(), if()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, AcceptVisitor(), if(), foreach(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, BlurTerraformingOperation()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetNextSpawnTime(), OnMemberDead(), ToString(), Update(), ToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, GetRespawnTime()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, Prepare(), Perpetuum.Data, GetValue(), SetValue(), Rollback(), Commit()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), if(), foreach(), AddAutoMarketItemViewModel()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetAllActivePresences(), HasActivePresence(), INpcPresences, GetNextPresence(), Perpetuum.Zones.NpcSystem, GetActivePresence()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, OnBalanceUpdating(), OnCommited(), SetBalance(), GetBalance(), CorporationWallet()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, if(), Perpetuum.Zones.Effects, OnTick(), OnRemoved()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendPacket(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), ToCharacters()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, foreach(), Open.Nat.Upnp, MappingException(), BuildMessageBody(), GetXmlDocument(), catch(), BuildHttpWebRequest()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), PerpetuumException(), if(), GangDelete()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, if(), AcceptVisitor()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, HandleRequest(), TechTreeDonate(), using(), Perpetuum.RequestHandlers.TechTree, if(), foreach()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, GetLineOfSight(), ResetLineOfSight(), Perpetuum.Units, UnitVisibility(), if(), ExpiringLosHolder()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, foreach(), Perpetuum.Units, IsRelated(), UnitProperty(), if(), CalculateValue()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, CorporationRentHangar(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), PerpetuumException(), if()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), Create(), Start(), AnonymousProcess(), Perpetuum.Threading.Process, Update()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), return(), Perpetuum.Zones.Training, TrainingDockingBase(), AcceptVisitor(), GetTrainingCorporation()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, foreach(), TakeDamage(), while(), ProcessFirstDamage(), CalculateKersValue()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, if(), TargetPainterModule(), Perpetuum.Modules.EffectModules, AcceptVisitor(), SetupEffect(), AddProperty()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, BitItem(), ComposeValue(), if(), foreach(), Perpetuum.AdminTool.ViewModels, AttributeFlagsPickerViewModel()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetRichestTile(), TargetRandomTile(), TargetPoorestTile(), TryInvokeStrategy(), GetStrategy(), IndustrialTargetSelectionStrategy()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), GetInfo(), TechTreeService(), Perpetuum.Services.TechTree, AddInfoToDictionary(), GetUnlockedNodes()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), UnitLock(), Perpetuum.Zones.Locking.Locks, ToString(), Equals(), AcceptVisitor()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, LockVisitor, VisitLock(), Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock(), ILockVisitor

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, if(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, GenerateNoise(), foreach(), while(), RandomWalkMineralNodeGenerator()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, if(), lock(), LoginQueueService(), SignInInfo(), SendQueueInfoToWaitingClients(), while(), DequeueAccountInfo()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, if(), OnFilterTextChanged(), foreach(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), AddSetThresholdViewModel()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), ApplyEffectModifiers(), OptimalRangeProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties, AddEffectModifier()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, AcceptVisitor(), Perpetuum.Modules, RemoteControlledDrillerModule(), OnAction(), DoExtractMinerals(), if()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, foreach(), MarketInsertAverageForCF(), using(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, AddProperty(), CreateAndConfigureRcu(), Perpetuum.Modules, IndustrialRemoteControllerModule(), SetupEffect(), if()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), using(), CheckContainerType()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), Perpetuum.RequestHandlers, MineralScanResultDelete, foreach(), HandleRequest(), if()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, HandleRequest(), MissionLogList, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), GetMissionLog()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, GetAngle(), for(), IsInRange(), if(), LineTo(), Perpetuum

### Community 602 - "Entity (Community 602)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateSuccessBeam(), OnPeriodOver(), using(), catch(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), AcceptVisitor()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, MissionForceAbort(), ProductionAbort(), CleanUp(), Perpetuum.Accounting.Characters, if(), CharacterCleaner()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), OnUpdate(), OnEnterZone(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), AcceptVisitor(), AddLock()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), ForceUpdate(), Perpetuum.EntityFramework, foreach(), DeleteTree(), DeleteTreeButNotRoot()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), ChatLoggerFactory(), Perpetuum.Common.Loggers, Format(), ChatLogFormatter, ChatLogEvent()

### Community 609 - "Entity (Community 609)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), Perpetuum.Modules, SupportRemoteControllerModule(), SetupEffect(), CreateAndConfigureRcu(), AddProperty()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), OnOkClick()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), ProcessEnquedAreas(), if(), ProcessStuff(), Init(), for(), foreach()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), Translate(), RefreshAsync(), catch(), AutoMarketOrdersViewModel()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, SetArea(), ILayer, SetValue(), GetArea(), GetValue()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, if(), SignalParticipationAsync(), MissionHandler(), foreach(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), if(), WithOwner(), WithDuration(), EffectBuilder(), WithPropertyModifier(), Build()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), CreateFromRecord(), NpcReinforcements(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), HasFlags(), Perpetuum.Zones.Terrains, Equals(), SetFlags(), BlockingInfo()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, Perpetuum.RequestHandlers.Sparks, if(), using(), PerpetuumException(), SparkTeleportSet(), HandleRequest()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangKick()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, if(), ToDictionary(), Perpetuum.Services.Relay, for(), GoodiePack

### Community 822 - "Entity (Community 822)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), Perpetuum.Zones.Environments, SampleEnvironment(), ListEnvironmentDescriptions(), IEnvironmentHandler

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnItemCountChanged(), OnNameChanged()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, Perpetuum.RequestHandlers.Standings, foreach(), ForceFactionStandings(), using(), HandleRequest()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, OnRiftRemovedFromZone(), if(), Update(), RiftSpawnPositionFinder(), while(), Perpetuum.Services.RiftSystem

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, if(), ZoneGetZoneObjectDebugInfo(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketGetInfo

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), Position(), return(), EntityDefaultOptions(), Perpetuum.EntityFramework

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionRemoveFacility()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), PerpetuumException(), if(), foreach(), GangRepository(), InsertMember()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), if(), HandleRequest()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): Trade.cs, Factory(), SendFinishCommand(), TransferItems(), SetOffer(), Perpetuum.Services.Trading, GetItems()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Build(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, HarvestLogEntry, Factory(), EnqueueHarvestLog(), while(), Perpetuum.Zones, Update()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), SparkHelper(), UnlockSpark(), if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactLoots(), GetArtifacts(), GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, IArtifactReader

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, MissionStart(), if(), Perpetuum.RequestHandlers.Missions, using(), HandleRequest()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), PollAnswer, using()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), for()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), AcceptVisitor(), if(), ToDictionary()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, foreach(), DistanceConstants, if(), Perpetuum.Zones, GetEnumDictionary()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), if(), Perpetuum.Common.Loggers, PerpetuumException(), BuildCommand()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RebuildPickItems(), foreach(), catch(), if(), OnPropertyChanged(), RefreshFilter()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, ChangeQueue, Add(), AddNewEntityName(), Clear()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, TryGetValue(), CopyTo(), Contains(), Clear(), ContainsKey()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnRemoved(), OnTick(), InvulnerableEffect, if(), Perpetuum.Zones.Effects

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), IIPAddressesProvider, Open.Nat.Utils, UnicastAddresses(), GatewayAddresses()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogger, if(), values(), Perpetuum.Groups.Corporations, BuildCommand()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, Perpetuum.RequestHandlers.Characters, if(), PerpetuumException(), CharacterRename(), HandleRequest()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, CorporationHangarSetAccess, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets, Init(), IEquipmentSetRepository

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Perpetuum.Threading.Process, Start(), Stop(), IProcess

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, GangInviteInfo(), Update(), if(), ForceRemove()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), foreach(), if(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), CombatPrimaryLockSelectionStrategySelector(), Create(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), OnAction(), foreach(), Perpetuum.Modules, if()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, if(), ToDictionary(), Perpetuum.Zones.Teleporting, SelectMany(), foreach()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, if()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, UpdatePlayerVisibility(), OnUnitsFound(), AcceptVisitor(), Perpetuum.Zones.ProximityProbes, ProximityProbe, GetNoticedUnits()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, ClearPlantBlocking(), if(), IsPassable(), IsBlocked(), for(), DamageToPlantOnArea()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), if(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, HandleRequest()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), RemoveAmmo()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, GetAllPublicDockingBases(), DockingBaseHelper(), CreateUnit(), return(), UnitHelper(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), Perpetuum.RequestHandlers.Production, using(), if(), HandleRequest()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), Divide(), DivideTicks(), Min(), Max(), Perpetuum

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, OnModuleDefinitionChanged(), PopulateModulePicks(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels, while(), CategoryFlagsMask()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), if(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), if()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral(), foreach(), HandleRequest()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), Prepare(), Perpetuum.Zones.Terrains.Terraforming, AcceptVisitor(), DoTerraform()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), ProximityProbeRemove, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Get(), IAccountRepository, Perpetuum.Accounting, GetBySteamId(), GetAccessLevel()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if(), MatchesFilter(), CategoryFlagsPickerViewModel()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), FieldTerminalInfo, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Search(), Open.Nat.Discovery, Receive(), AnalyseReceivedResponse(), ISearcher

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Factory(), action(), WithIDGenerator(), SetHomeRange(), FromDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), AcceptVisitor(), GetKioskInfo(), Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), CleanupAllAttackers(), NpcReinforcementSpawner(), SpreadAggro(), UpdateAggro(), if()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Dispose(), Create(), if(), AnonymousDisposable(), Perpetuum.Threading

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), if(), Update(), Perpetuum.Threading, fixed()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Extensions, using(), ExtensionBuyEpBoost()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), SendAllPresetsToCharacter(), FittingPresetDelete

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), catch(), NewSeason(), OnPropertyChanged(), NavigateToSeason(), LoadAsync()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, OnAction(), AddProperty(), ModifyValueByReactorRadiation(), AcceptVisitor(), OnError()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddTemplateRelationRowWindow(), InitializeComponent()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, using(), ForceDockAdmin(), HandleRequest(), ForceDock

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionFlush()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), HandleRequest(), KioskInfo, Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, ExecuteHelper(), DbQuery(), Execute(), SetParameter(), foreach(), if()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), LevelTerraformingOperation(), ProduceDirection()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers.Zone

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectHandler, OnEnterZone(), AddEffect(), RemoveEffect()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetRegisteredCharacters(), ReloadRegistration(), Perpetuum.Zones.PBS, CharactersRegisterHelper(), GetMaxRegisteredCount()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 823 - "Entity (Community 823)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, DoHarvesting(), LargeHarvesterModule(), CreateBeam(), if(), catch()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), IntrusionScannerAmmo()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), GetAllActivePresences(), GetActivePresence(), HasActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Prepare(), Perpetuum.Data, _onCommit(), Commit(), InDoubt()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), foreach(), Perpetuum.Services.Looting, AddMany(), AddWithStack()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Perpetuum, PerpetuumException(), if(), Check(), Argument()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), SendDrawFunctionFinished(), PlaceOneType()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), GetNpcLootInfos(), ILootService, Perpetuum.Services.Looting, GetIntrusionLootInfos()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), AddKeyWindow(), OnCancelClick()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, ProximityProbeRegisterSet(), using(), if(), HandleRequest()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), LineOfSight(), CylinderIntersection(), GetAltitude(), Perpetuum.Zones, LOSResult

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator(), IntIDGenerator(), CreateLongIDGenerator(), CreateIntIDGenerator()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, catch(), HostStateService, Perpetuum.Host, OnStateChanged(), if()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Perpetuum.PathFinders, Heuristic(), _calculator(), Calculate()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), AddProperty(), CheckAccuracy(), FirearmWeaponModule(), Perpetuum.Modules.Weapons

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), Perpetuum.ExportedTypes, HasFlag(), return(), EntityAttributeFlags()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), foreach(), Perpetuum.RequestHandlers.Channels, if(), HandleRequest()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Enter(), ToAggressorAI(), FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Update()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), InitializeComponent(), if(), PackagesView(), Perpetuum.AdminTool.Views

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ScoringModeOption(), OnPropertyChanged(), ActivityTypeOption(), foreach(), if()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, if(), HandleRequest(), using(), ZoneSetRuntimeZoneEntityName, Perpetuum.RequestHandlers.Zone

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), IIndustrialValueManager, Remove(), Contains()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): Module.cs, if(), foreach(), ApplyRobotPropertyModifiers(), Module(), OnUpdateProperty(), AddProperty()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), NewTemplateWindow(), OnCreateClick(), InitializeComponent()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackersRepository, SapAttackers(), CreateSapAttackersSpawn()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), while(), OnBackClick(), SeasonDetailView()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, foreach(), GetInsurancePrice(), InsuraceFacility(), InsuranceBuy(), return(), if()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), SetLoots(), SetAlive(), incrementLifeSpan(), PopRelic(), if()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, LoadFlocks(), CreateFlockConfigurationBuilder(), for(), Perpetuum.Zones.NpcSystem.Presences, DirectPresence(), _flockConfigurationBuilderFactory()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, ArenaRelic, PopRelic(), SetAlive(), Perpetuum.Services.Relics.Relics, if()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAll(), FlockConfigurationRepository(), Delete(), cast(), GetAllByPresence()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick(), NewEntityWindow(), OnCancelClick()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), HandleRequest(), BaseGetMyItems(), if(), Perpetuum.RequestHandlers

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), if(), CharacterDelete(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, if(), HandleRequest(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, using()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), if(), BodyPullThreatHelper(), ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationSearch

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneDecorSet, PerpetuumException(), HandleRequest()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Activate(), RespecToken, Perpetuum.Items, PerpetuumException()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, HandleRequest(), foreach(), if()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest(), IntrusionSetDefenseThreshold, if()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), HandleRequest(), LoadCwData(), Perpetuum.RequestHandlers.Characters, CharacterWizardData()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, CorporationInviteReply(), Perpetuum.RequestHandlers.Corporations, using(), if(), HandleRequest()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, catch(), Discover(), UpnpSearcher(), Exception(), if(), foreach()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, if()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, if(), ExecuteTerraforming(), CalculateBufferOffset(), FillBufferWithCurrentAltitude(), DisplaySlopesFromBuffer(), return()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), while(), VisitLiquidLayer(), VisitOreLayer()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, AccountGet(), if()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountDelete(), if(), HandleRequest()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountOpenCreate(), if(), PerpetuumException()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, AddProperty(), OnApplyingEffect(), CanApplyEffect(), SetupEffect()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), ModifyValueByReactorRadiation(), AcceptVisitor(), OnError(), Perpetuum.Modules, OnAction()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, CharacterCheckNick(), catch(), if(), HandleRequest()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), ToRetreatCombatDroneAI(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToAggressorAI(), Update()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, InitializeComponent(), AutoMarketView(), if(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), OnOkClick(), InitializeComponent(), Perpetuum.AdminTool.Views, AttributeFlagsPickerWindow()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), CreateEffect(), UpdateAllProperties(), Perpetuum.Modules.EffectModules, ShieldHardenerModule()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), Perpetuum, if(), TryCreate(), Factory

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor(), OnError(), OnApplyingEffect(), SetupEffect()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Insert(), Get(), CharacterFittingPresetRepository(), GetAll()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): LandMine.cs, IsDetected(), CheckDeploymentAndThrow(), GetThis(), if(), UpdateVisibility(), OnDead()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), CachedTechTreeService(), AddInfoToDictionary(), GetUnlockedNodes(), Perpetuum.Services.TechTree

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, if(), foreach(), Perpetuum.Zones.Teleporting, GetWorldTargets(), TeleportWorldTargetHelper()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), MissionReset(), if(), Perpetuum.RequestHandlers.Missions, using()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), Perpetuum.Services.TechTree, ITechTreeService, NodeUnlocked()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, ITradeService, GetTrade(), ClearTrade(), AddTrade()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), HandleRequest(), ZoneForceDeconstruct, using(), Perpetuum.RequestHandlers.Zone

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), foreach(), WarmUpEnergyState(), if(), EnergyStateFactory(), ActiveEnergyState()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), Perpetuum.Modules.EffectModules, SetupEffect(), CalculateCorePerTick(), AddProperty()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetSave(), using(), SendAllPresetsToCharacter()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneItemShopList, PerpetuumException(), HandleRequest()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem, DeactivatePresence(), INpcPresence

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, foreach(), HandleRequest(), if(), ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), Generate(), foreach(), GetInfos(), Perpetuum.Services.Looting

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdminCommand(), IsAdmin(), TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands, commandMethod()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, ChannelManager(), foreach(), UpdateChannel(), DiscordIntegrationMessage(), LeaveChannel(), if()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, CoTEffect, SetCorePerTick(), OnTick(), Perpetuum.Zones.Effects, if()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Delete(), IZoneUnitRepository, Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), using()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, foreach(), PassiveHackingSAP(), UpdatePlayerScores(), if(), CheckPlayersInRange(), CheckInactivePlayers()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, foreach(), for(), CreateTerrainDataFilename(), if(), while(), LayerFileIO()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetCharacterHighScores(), GetHighScores(), Perpetuum.Services.HighScores, UpdateHighScore(), IHighScoreService

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, IsBetween(), Perpetuum, ToString(), GetHashCode(), FromDelta(), return()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, if(), HandleRequest(), PBSSetReimburseInfo

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), CorporationDocumentOpen, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint, using(), SendSafeSpawnPoints()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), AddSafeSpawnPoint(), NpcAddSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 904 - "Entity (Community 904)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), HighScoreService, Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), where()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), ProfitingOwnerSelector, if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartConfigMission(), PerpetuumException(), GetFinishedAndLastMissions(), if(), TriggeredMissionStart(), SelectAndStartRandomMission()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), ReadMissionInProgressByRecord(), if(), FindMyStructure(), foreach(), for()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, catch(), foreach(), HandleRequest(), ZoneDrawDecorEnvByDef

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetGroupInfos(), GetNodes(), TechTreeInfoService, Perpetuum.Services.TechTree

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks, if(), TerrainLock()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, switch(), return(), GetMyKillReports, HandleRequest()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), CheckReinforcements(), OnSpawning(), if(), DoSpawning(), ExpireWave()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugInfo(), Error(), Perpetuum.Log, Logger(), DebugWarning(), Exception()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Perpetuum, Message(), Parse(), ToString()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneSetLayerWithBitMap(), using()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent(), PwdBox_PasswordChanged(), if()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), GetCommon(), ISparkTeleportRepository, Perpetuum.Services.Sparks.Teleports, GetAllByCharacter()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), Perpetuum, action(), for(), if()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, Advance_SimpleTarget(), MissionTargetInProgress(), AdvanceTarget_WithQuantity(), WriteSuccessLog(), PerpetuumException(), if()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, if(), RespawnAllDeadNpcs(), Log(), NormalFlock(), CreateMemberInZone(), ModifyRespawnMultiplier()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), AccountBan(), if()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, HandleRequest(), AccountUnban(), PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), Perpetuum.Items, Initialize(), AddProperty(), ServerWideEpBooster

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), OnReloadClick(), PresenceFlocksWindow(), InitializeComponent()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow(), OnConfirmClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, catch(), EventListenerService(), NotifyListeners(), PublishMessage(), if(), lock()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetDefaultPrice(), Perpetuum.Items, GetAverageWorldPriceByComponents(), Factory(), GetAveragePrice(), LoadPrices()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, InsertToDb(), if(), FromRecord(), Perpetuum.Services.MissionEngine.Missions

### Community 902 - "Entity (Community 902)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), Perpetuum.Services.MarketEngine, GetBaseEid(), IsVisible(), CreateCollector(), GetAveragePriceByMarket()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), PerpetuumException(), UpdateGlobalPurchaseCount(), GetAll(), ItemShop(), if()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), PerpetuumException(), Perpetuum.RequestHandlers, if(), LoadAccount()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, if(), using(), Perpetuum.RequestHandlers.Socials, SocialDeleteFriend, HandleRequest()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), DeleteAllRegistered(), ToDictionary(), if(), foreach(), CorporationDocumentConfig()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, GetInvites(), AddInvite(), RemoveInvite(), Perpetuum.Groups.Gangs, IGangInviteService

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), MissionDeliver(), if(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Clear(), IThreatManager, Contains(), Remove()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), Load(), Save(), Perpetuum.AdminTool.Settings, AppSettingsStore

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Identifier(), OfNullableInt(), Of(), OfNullableLong(), Perpetuum.AdminTool.Editing

### Community 905 - "Entity (Community 905)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), Update(), if(), Perpetuum.Services.Daytime, Subscribe(), OnSubscribe()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, AddPresence(), CreatePresence(), GetPresences(), Perpetuum.Zones.NpcSystem.Presences

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, CoreBoosterModule(), ConsumeAmmo(), OnAction(), Perpetuum.Modules, if()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, Perpetuum.Modules, AcceptVisitor(), AddProperty(), ArmorRepairModule(), ArmorRepairerBaseModule(), UpdateProperty()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode, HandleRequest(), if(), using()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, OnGathererMaterial(), CalculateEp(), GathererModule(), if(), Perpetuum.Modules

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), if()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, DrawEnvironmentWithMirrorAndTurns(), foreach(), CleanEnvironmentWithMirrorAndTurns(), using(), CleanEnvironmentFromLayers(), if()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), Perpetuum.AdminTool.ViewModels, Refresh(), foreach(), SeasonStatisticsViewModel()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), Perpetuum.AdminTool.Common, if(), EnumIntConverter, ConvertBack()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, foreach(), SelectRandomFlockByPresence(), if()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, values(), InsertArtifact(), DeleteArtifact(), ZoneArtifactRepository()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Delete(), Update(), DefaultZoneUnitRepository(), Insert(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Converter, Convert(), InsertToDb(), GetAllByCharacter(), DeleteFromDb(), Perpetuum.Groups.Corporations.Applications

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnSpawned(), OnPresenceExpired(), foreach(), if()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Pack(), ItemPacker, if(), foreach(), PerpetuumException(), Perpetuum.Items

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveResearchCost(), RemoveTechTreeRow(), RemoveEnablerExtension(), foreach(), if(), HasDuplicatePointTypes()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, foreach(), TechTreeResearch

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckCombatState(), CheckContainerType(), CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddNpcLootRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), if(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, HandleRequest(), using()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), CoreFromEnergyWell(), Perpetuum.Zones.PBS.Reactors, FeedWithItems(), PBSActiveObjectAction(), ToDictionary()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), ItemRepairer, foreach(), Repair(), Perpetuum.Items

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, if(), GetCalibrationDefaults(), IsMatchingWithItem(), RandomResearchKit()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, OutpostPrototyper, OutpostMill, OutpostRefinery, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, UpdateActive(), GetAll(), Insert()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), CombatPrimaryLockSelectionStrategyBuilder(), WithStrategy()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementNpcScore(), IncrementPlayerScore(), OnTakeOver(), OnDamageTaken(), foreach(), Perpetuum.Zones.Intrusion

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, Perpetuum.RequestHandlers, BaseListFacilities(), if(), HandleRequest(), switch()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigDict(), HandleRequest(), return(), GetDefinitionConfigUnits(), Perpetuum.RequestHandlers

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, if(), GetCharacterIDs(), foreach(), Perpetuum.Accounting.Characters, ToCharacter()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, _onExit(), Create(), IState, _onEnter(), _onUpdate()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, Add(), foreach(), Perpetuum.Timers, Update()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting, VisitTeleport(), VisitMobileWorldTeleport()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone, foreach(), catch()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), DefaultZoneUnitReader(), foreach()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayer(), GetCharacters(), Perpetuum.Zones, SendMessageToPlayers(), GetPlayerOrThrow(), ToPlayerOrGetOwnerPlayer()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, GenerateArtifacts(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, foreach(), CompositeArtifactGenerator()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), BuildStatusMessage(), ExpiringPBSDockingBase(), SendMailStatusAsync(), OnFirst(), if()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, GangInvite(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if(), PerpetuumException()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), HandleRequest(), switch(), TryGetRobotFromZone(), Perpetuum.RequestHandlers, foreach()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), IntrusionSAPGetItemInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithTargetPosition(), BeamBuilder(), WithSourcePosition(), WithPosition(), if(), WithDuration()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentTake, using()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Init(), ToDictionary(), Factory(), Perpetuum.Services.ProductionEngine, for(), WriteToSql()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, AccountConfirmEmail(), HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 825 - "Entity (Community 825)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreateLayerPath(), MoveLayerFile(), Perpetuum.IO, ReadLayerAsByteArray(), CreatePath()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), ArmorHardenerModule, AcceptVisitor(), if()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, if(), NpcBossInfoBuilder(), GetBossInfoByFlockID()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), Stop(), Perpetuum.Groups.Gangs, OnGangDisbanded(), GetInvites(), foreach()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), PresenceFlocksViewModel(), catch(), ReloadAsync()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Update(), EnqueueMiningLog(), Perpetuum.Zones, MiningLogEntry, Factory(), while()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetTargetTeleport(), SetTargetZone(), TeleportDescriptionBuilder(), SetType(), SetSourceZone()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), HasValue(), if(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), MarketGetDefinitionAveragePrice(), if()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, using(), MarketFlush(), foreach(), HandleRequest()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onNext(), _onError(), _onCompleted(), Perpetuum.Reactive

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), SettingsLoader(), foreach(), Perpetuum.Common, if()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDeconstruct(), GetByTargetDefinition(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, GetNameByZoneId(), ZoneStorage, return(), Perpetuum.Zones, Get()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Missions, MissionGetOptions()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, GetDynamicTemplateDefinition()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, if(), HandleRequest()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, OnValidate(), CreateFromDictionary(), OnBuild()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, DetectionModule(), AddProperty(), SetupEffect()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), DoRefresh(), Perpetuum.Services

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), if(), GetMember(), Channel(), SendToAll()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, ChangeModule(), HandleRequest(), using()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Perpetuum, HandleRemovedCacheItem(), Clear(), foreach(), DateTimeOffset()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, Perpetuum.RequestHandlers, HandleRequest(), GetAggregateFields(), LoadAggregateInfos()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), Perpetuum.Services.Mail, MassMail, ToDetailedDictionary()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), RobotTemplateList()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Convert(), Perpetuum.AdminTool.Common, InverseBoolConverter, ConvertBack()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), UpdateNews

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), EntityFactory(), Create()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), Perpetuum.Zones.Artifacts, ToString()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), ProductionResearch(), Perpetuum.RequestHandlers.Production, using()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Wallet(), GetBalance(), Perpetuum.Wallets, OnCommited(), ToString()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingRewardRepository(), GetAllRewards(), TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Perpetuum.Zones.Training.Reward, Build(), TrainingRewardBuilder()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionPrototypeStart()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), if(), PollGet, Perpetuum.RequestHandlers

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, using(), HandleRequest(), ProximityProbeSetName(), Perpetuum.RequestHandlers

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, if(), ApplyFieldEffect(), FieldEccmEffectGenerator(), AddProperty(), GetTargetsByPosition()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), OnSave(), Init(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, MailUsedFolders, HandleRequest(), if()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions(), GenerateConfigMissionOptions()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, Perpetuum.AdminTool.EquipmentSets, LoadAllSetsAsync(), LoadMembersAsync(), LoadAggregateFieldsAsync(), LoadThresholdsAsync()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), IsNullOrEmpty(), Perpetuum, foreach()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Account, Perpetuum.Accounting, ToDictionary()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationPayOut, HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), if(), GetBeamByDefinition(), Perpetuum.Zones.Beams

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder, FindNextRoamingPosition(), FindSpawnPosition()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), TrainingZoneArtifactReader, Artifact()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetList

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, LoadItemOrThrow(), LoadItem(), if(), PerpetuumException()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, IPropertyModifierCollection, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), if(), StandingList()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), ForceStanding(), using(), Perpetuum.RequestHandlers.Standings

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), HandleRequest(), TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, Perpetuum.RequestHandlers.Corporations, using()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer, switch()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, ZoneFillGroundTypeRandom, PickRandom(), Perpetuum.RequestHandlers.Zone, HandleRequest(), IsGroundTypeFilled()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherEventListener(), _onNext(), Perpetuum.Services.Weather, WeatherMonitor()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ExtensionInfo(), ToString(), ToDictionary()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), OnSummonSuccess(), NpcEgg, Perpetuum.Zones.NpcSystem

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), using(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration(), ToString(), PresenceConfiguration()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), AcceptVisitor(), if()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransfer, using()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), Perpetuum.RequestHandlers, ZoneSOS(), HandleRequest()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), using(), GoodiePackRedeem(), Perpetuum.RequestHandlers

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionMySitesLog, if()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, GangCreate(), HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), HandleRequest(), ExtensionReset, Perpetuum.RequestHandlers.Extensions

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, HandleRequest(), GetNews, if()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), GetByPresence(), RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, DoGiveExtensionPointsToAccounts(), Update(), WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), using(), HandleRequest()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), NullLootGenerator, Generate()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), PerpetuumException(), DeliverMissionByRequest(), DeliverSingleMission()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), LoadAllAsync(), FlockLoad, FlockSummary

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), FriendInfo(), ToString(), Perpetuum.Services.Social

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), ColoredConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), Log(), DelegateLogger(), Perpetuum.Log.Loggers

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetNote, HandleRequest()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterTransferCredit, if()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), DefaultPropertyModifierReader, GetByDefinition(), Perpetuum.Items

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterIsOnline()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone, if()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), Create(), switch()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates, GateDeployer()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefine()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), GetWinnerCorporationEid(), AppendTopScoresToPacket(), OnDead(), if()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), using(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Channels, if()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationVoteSetTopic

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawDecorEnvironment, using()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), ToString(), PlantRule(), CheckConsistency(), GetBlockingHeight()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), Contains(), LazyLookup(), Perpetuum.Collections

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailMoveToFolder, using()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetProduction(), Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTarget()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Start(), if(), AddInvite(), GangInviteService(), Update()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, Perpetuum.RequestHandlers, using(), while(), foreach(), HandleRequest()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteDelete, HandleRequest(), using()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), CreatePresence(), AddPresence(), PresenceManager(), if()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CheckGlobalLimit(), Perpetuum.Services.ItemShop, CreateTargetItem(), RemoveFromContainer(), ToDictionary()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), FindNextRoamingPosition(), RunTask()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Perpetuum.Services.ExtensionService, Get()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), Perpetuum.Containers, LimitedBoxContainer, AcceptVisitor()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), IN(), Perpetuum.AdminTool.NewItem, LoadAsync(), LoadCloneExtendedAsync()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), return(), GetHashCode(), FromLength(), Perpetuum

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootGenerator(), if(), GetLootItemBuilder(), RelicLootItems(), RelicLoot()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), ExtensionCategoryList()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), GetRifts

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, Perpetuum.EntityFramework, if(), ToDictionary(), DefinitionConfig()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), if(), Perpetuum.Deployers, AreaBombDeployer()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, OnCharacterLogin(), RecordActivity(), Perpetuum.Services.Seasons

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MassMailSend

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), ToEnumerable(), Perpetuum.Data, return()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, CalculateValue(), if(), Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), if(), Create(), ItemPropertyModifier(), Modify()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Init(), GetAll(), Perpetuum.Items.Templates, CachedRobotTemplateReader()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), Destination(), if(), CustomRiftConfigReader(), CustomRiftConfig()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Update(), NullMovement, Start()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), Perpetuum.Host.Requests, IRequestHandler, HandleRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), TryGetPlayer(), ZoneManager, IZoneManager, Perpetuum.Zones

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToString(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, Update(), foreach()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), SetID(), FlockConfigurationBuilder(), WithDefinition(), With()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, builder(), Build(), AnonymousBuilder()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToString(), ToDictionary()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), if(), ToEnumerable(), return(), GetNames()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), lock(), if(), OnRequipUnit(), DamageProcessor()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit(), if(), HandleRequest()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): StackTo.cs, HandleRequest(), Perpetuum.RequestHandlers, catch(), StackTo, foreach()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Visit(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerAreaUpdated(), Perpetuum.Zones.Terrains, LayerUpdated()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), SparkExtensionsReader, foreach(), Perpetuum.Services.Sparks

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, return(), Perpetuum.Services.RiftSystem.StrongholdRifts, foreach(), Update(), if()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), using(), PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, using(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), catch()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), foreach(), if(), Perpetuum.Robots

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, FindSpawnPosition(), RiftManager(), SpawnRift(), PvpRiftSpawnPositionFinder(), PveRiftSpawnPositionFinder()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, TransferData(), HandleRequest(), if()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSetAvatar

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, CharacterList(), HandleRequest(), foreach()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), ExtensionHistory(), GetExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), HandleRequest(), IntrusionSAPSubmitItem, Perpetuum.RequestHandlers.Intrusion

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), using()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), EffectPacketBuilder(), if(), Perpetuum.Zones.Effects

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, GetCredit(), Perpetuum.Accounting.Characters, CharacterCreditService, SetCredit()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, if(), LoadFromGenxy(), PopulatePicks(), foreach(), RebuildSlots()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), IsPassed(), Perpetuum.Timers, GlobalTimer()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, fixed(), catch(), SetKeepAlive()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), WriteHexInteger(), for(), if(), WriteChar()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed(), foreach(), return(), if()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), IndustrialTurret(), Kill(), if(), IsHostile()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, TryInvokeCommand(), WriteLogToDb(), ParseAdminCommand(), if(), AdminCommandRouter()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), MailDeleteFolder, using(), Perpetuum.RequestHandlers.Mails

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), MailOpen, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MassMailDelete

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, LoadAllAsync(), while(), NpcLootRepository()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Gangs, if(), GangInfo()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemList()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, HandleRequest(), RobotEmpty, using()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, using(), MineralScanResultUploadFromItem, HandleRequest()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, ApplyBlobPenalty(), UpdateBlob(), Perpetuum.Zones.Blobs

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), PBSFeedableInfo, if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, ContainerLogger(), AddLogEntry(), WriteLog(), if(), foreach()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), RandomWalkableOnCircle(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), ApplyMiningAmountModifier(), AddProperty(), Perpetuum.Modules, CalculateValue()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterSettingsGet

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), if(), ToDictionary(), Perpetuum.Services.Sparks

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), SparkTeleportRepository(), if(), NotImplementedException(), CreateFromRecord()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentSubmit, using()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), using(), MissionAdminTake()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, SendReimburseInfo(), PBSGetReimburseInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, if(), GetThis(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), UpdateVisibility()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DoExtractMinerals(), DrillerModule(), foreach(), CheckEnablerEffect(), if()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), PBSObjectSaver(), if(), Perpetuum.Zones.PBS

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver, using(), HandleRequest()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit(), SetCredit()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailOpen, HandleRequest()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, MarketTaxChange, HandleRequest(), using()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionAbort()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, if(), HandleRequest(), ItemCountOnZone(), Perpetuum.RequestHandlers

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), FindContainerOrThrow(), FindContainer(), ZoneExtensions, Perpetuum.Zones

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), GiftOpen()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, IArtifactRepository

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), ConsumeAmmo(), CreateBeam(), Perpetuum.Modules.Terraforming, using()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), if(), foreach(), SetComponents(), RandomCalibrationProgram()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, Activate(), ToDictionary(), GetTeleportDescriptions(), AcceptVisitor()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), if(), for(), UpdateControlInfoWithinRange(), using()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), BuildScanResultPacket(), HandleOffensivePVPCheck(), Perpetuum.Zones.Scanning.Modules, ScanItems()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), PrintDebug(), GetLootItems(), if(), IsInAssignment()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), InactiveAI(), ToInactiveAI()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToGatheringIndustrialDroneAI()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), InterzoneRoamingPresence(), InterzonePresence(), OnFlockRemoved(), if()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, Init(), catch(), if(), using(), RecalculatePricesAndRenewOrders()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, ApplyEffectModifiers(), GetValueByPlantType(), CalculateValue(), switch(), Perpetuum.Modules.ModuleProperties

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, IsRelated(), CalculateValue(), AddEffectModifier(), foreach()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, HandleRequest(), ProductionMergeResearchKitsMulti(), using(), Perpetuum.RequestHandlers.Production

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), OnMineralScanned(), Scanner(), Perpetuum.Zones.Scanning.Scanners

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), GetHashCode(), WriteLog(), if(), PBSConnection()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), MineralScanResultCreateItem, Perpetuum.RequestHandlers

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), EnableSelfTeleport(), Perpetuum.RequestHandlers

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, Activate(), CalibrationProgramCapsule(), CalibrationCapsuleRecord()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, CorporationDocumentDelete, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, CharacterSearch, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, RedeemableItemActivate()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteApplication, HandleRequest()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), Init(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine, ProductionComponent()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, ProductionUnrepairItem, using(), HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionHistory

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, IArtifactLoot, GetLootItemBuilder(), ArtifactLoot()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), AccountCreate(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct, HandleRequest(), using()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), int(), Perpetuum.Services.Sessions, ToString(), if()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), RegisteredPlayer(), foreach(), AlarmSwitch(), if()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), toDictionary(), Perpetuum.Services.Mail, TrackedMail

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), IsNotNull(), ArgumentNullException(), IsTrue(), Open.Nat.Utils

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), OnError(), AcceptVisitor()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertStats

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), TransportAssignmentGiveUp, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), GenerateTerritoryDictionary(), HandleRequest(), PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, if(), Update(), ServerInfoService()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, AcceptVisitor(), ToDictionary(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, Activate()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), if(), while(), new(), using()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckPvpState(), CheckCombatState(), CheckContainerType()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, for(), Query(), while(), foreach()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, OnStartup(), if(), Shutdown()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, Perpetuum.Services.Standing, GetStandingForDefaultAlliances(), GetStanding(), SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketStateRequestHandler()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Intrusion

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), IsPassable(), Build(), Generate(), Perpetuum.Zones.Terrains

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), ZoneSampleDecorEnvironment, using(), Perpetuum.RequestHandlers.Zone

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), CreateDeployableItem(), PerpetuumException(), if(), Perpetuum.Deployers

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), Perpetuum.RequestHandlers, SignOut, using()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), SelectActiveRobot(), using()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterNickHistory, foreach(), HandleRequest()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), Perpetuum.Zones.Terrains.Materials, MaterialInfo, ItemInfo()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), IAltitudeLayer, Perpetuum.Zones.Terrains, GetAltitude(), GetValue()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), GetMaterialInfo(), LoadMaterials(), Perpetuum.Zones.Terrains.Materials

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest(), RemoveMissionStructure

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), for(), if(), Perpetuum.Zones.Terrains

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeLockedEp()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), RequestInfiniteBox, Perpetuum.RequestHandlers, HandleRequest()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands, Create()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), EnergyStateFactory(), ActiveEnergyState(), WarmUpenergyState(), PBSFacilityUpgradeNode()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, return(), if(), WallHealerDeployer(), DecreaseMedicineAmount(), InitMedicine()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, _formater(), Format(), DelegateLogEventFormatter(), Perpetuum.Log.Formatters

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), PriceCalculator(), ItemPriceHelper(), Visit(), if()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), Dock, using()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), FiniteStateMachine, Perpetuum.StateMachines, ChangeState()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, Find(), CheckResult(), FindClosestWalkable()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Insert(), Delete(), Update(), Perpetuum.Robots.Fitting, if()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, catch(), Perpetuum, if(), LogExceptions()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, TryGetValidPosition(), return(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), ValidateMessage()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), using(), ProductionCancel(), Perpetuum.RequestHandlers.Production

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Ground(), GetCenter(), Perpetuum, GetRandomPosition(), Point()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, HandleRequest(), RequestStarterRobot, Perpetuum.RequestHandlers, using()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), foreach(), if(), OnPropertyChanged(), catch()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), SentryTurretIdleAI(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, ToActiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, Update(), TurretAI()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, if(), TrainingKillSwitch

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository, CreateOreNPCSpawn()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, CanRefresh(), OnOrderTypeFilterChanged(), foreach(), if(), ApplyFilter()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Perpetuum.Containers.SystemContainers, DefaultSystemContainer, return(), Create()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, SetDecor(), if(), catch(), return(), DecorHandler()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), using(), GetWebResponse(), if(), InvokeAsync()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Builder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEvent, TransactionLogEventBuilder()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, Perpetuum.Units.DockingBases, Visit(), SelectSpawnPosition()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), using(), CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationForceInfo

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationGetDelegates

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), CorporationHangarFolderSectionCreate(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnUpdated(), for(), Layer(), OnAreaUpdated()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), Enter()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Build(), Create(), Validate(), ToDictionary()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), if(), SocialService

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), PseudoThreat(), RefreshThreat()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, foreach(), PBSEnergyWell(), SaveToDb(), if(), return()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarLogClear, HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Dispose(), Subscribe(), Observer, Perpetuum.Reactive

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), HandleRequest(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), WreckBeamBuilder(), Perpetuum.Units, Build()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, switch(), Create(), CheckDockedState(), IContainerAccessChecker

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, Perpetuum.RequestHandlers.Production, ProductionLineCalibrate(), HandleRequest(), using()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, if(), HandleRequest(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Enter(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), GetAll(), IPresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, OnUpdate(), PBSActiveObjectAction(), LazyInitCycleTime(), Perpetuum.Zones.PBS, PBSActiveObject()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), UpdateSlopeByArea(), CheckSlope(), for(), SlopeLayer()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), if(), ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), HandleMessage(), if()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, Perpetuum.Services.EventServices.EventProcessors, GetEffect(), TryGetGameTimeMessage(), HandleMessage(), TryGetWeatherMessage()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), GangModule(), SetupEffect(), Perpetuum.Modules

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), CompositeLogger(), foreach(), Perpetuum.Log.Loggers

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), if(), ProcessManager(), StopProcess(), catch()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), foreach(), UnitPropertiesUpdatePacketBuilder()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, CanApplyEffect(), AcceptVisitor(), OnStateChanged(), Perpetuum.Modules.EffectModules, OnAction()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), Factory(), GetOrAddCorporation(), Perpetuum.Groups.Corporations, switch()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if(), DirectionalScannerAmmo

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), ZoneMakeGotoXY()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Clear(), Perpetuum.Zones.Beams, Add()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Dispose(), EPBonusEventService(), using(), Init(), if()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, SendStateToClient(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), IRelayStateService

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyFromStreamToArea(), CopyAreaToByteArray(), Perpetuum.Zones.Terrains, IUpdateableLayer

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, BaseGetInfo(), if(), HandleRequest()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), AddProperty(), FieldReactorStabilizerEffectGenerator(), if()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneItemShopBuy

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, CanRefresh(), Translate(), AutoMarketStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Unpack(), ItemUnpacker, Perpetuum.Items

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), Perpetuum.Players, ErrorPacketBuilder(), Packet()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationHangarSetName

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, if(), CorporationMyStandings(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), using(), JumpAnywhere(), Perpetuum.RequestHandlers.Zone

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), ToDictionary(), ToString(), randomQuantity(), Perpetuum.Items

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, Tag(), GetTagger(), Perpetuum.Units

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), ZoneRemoveByDefinition

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), InitStateMachine(), GrowingNPCBasePresence(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetLayerByType(), Perpetuum.Zones.Terrains, ITerrain, GetMaterialLayer()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, NpcMessage(), GetMessage(), GetPlayerKiller(), Perpetuum.Services.EventServices.EventMessages

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), HandleRequest(), CorporationRename(), Perpetuum.RequestHandlers.Corporations

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, CanUse(), GenxyException(), if(), PerpetuumException(), switch()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), HandleRequest(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): Zone.cs, MeasureUpdate(), if(), foreach(), UpdateUnits(), UpdateSessions()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), EpForActivityDailyLog

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), foreach(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationCreate()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Load(), CachedRobotTemplateReader(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, Stop(), catch(), Start(), if()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters, if()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, if(), Perpetuum.Bootstrapper.Modules, Load()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), HandleRequest(), ZoneCopyGroundType(), Perpetuum.RequestHandlers

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, CompositeArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, AddReader(), GetArtifacts()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, Perpetuum.AdminTool.Settings, if(), ConnectionSettings, BuildConnectionString()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest(), MarketCleanUp()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Perpetuum.Collections.Spatial, Size(), Grid

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetEnablerExtensions(), GetAllRaceExtensions(), GetCharacterDefaultExtensions(), ExtensionReader(), if()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Channels, ChannelCreate()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Gift(), Open(), Perpetuum.Items

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), OnFilterTextChanged(), MatchesFilter(), AddSetMemberViewModel()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), catch(), Dispose(), PlayerMoveChecker(), if()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, Perpetuum.RequestHandlers.Production, using(), ProductionCPRGForge(), HandleRequest()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Container, GetOrThrow(), GetContainersWithItems(), return(), Perpetuum.Containers

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneClearWalls, if()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), if(), RealMaxSlotsPerCharacter(), ReprocessQuery(), Reprocessor()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), TradeRetractOffer(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, DoTeleport(), ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), Convert(), Perpetuum.Converters, _converter()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset, HandleRequest(), using()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), AllianceGetDefaults(), Perpetuum.RequestHandlers

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDetails()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), GetNextPresence(), for(), NotImplementedException()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances(), HandleRequest()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionGetInsurance, HandleRequest()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, EntityAttributeFlags(), Perpetuum.AdminTool.Templates

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), return(), NormalRoamingPathFinder(), if()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), if(), return()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), return(), Perpetuum

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), Get(), CreateRobotFittingPresetFromRecord(), DeleteById()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), for(), if(), ZoneEnvironmentHandler()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), VolunteerCEOService(), if(), GetExpiredVolunteers()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, MtProductsModule, Load()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, ContainsOrEquals(), ParentOf(), CategoryFlagsNode

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessReceivedRawData(), for(), Perpetuum.Network, OnProcessOutputPacketData()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetLayerByType(), GetMaterialLayer(), Perpetuum.Zones.Terrains

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), Perpetuum.Modules, OnAction(), AddProperty()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), IConvertible, Perpetuum.Converters

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetItem(), SetInvolvedCorporation(), SetContainer()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentConfig()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, _onSubscribe(), AnonymousObservable()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), OnUpdating(), if(), Perpetuum.Zones.Terrains

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), OnAction(), Perpetuum.Zones.PBS, ConsumeAmmo()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), MissionListRunning(), Perpetuum.RequestHandlers.Missions

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TriggerMissionStructure

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, foreach(), ArtifactLootItems(), GenerateLoot()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), Node(), catch(), FreeRoamingPathFinder()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), if(), GetZone(), foreach()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), GetEpForNpc(), Perpetuum.Zones.NpcSystem

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), Perpetuum.Services.Trading, ToDictionary(), ItemTradeInfoBuilder

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), foreach(), SetStatus(), catch()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), StringEqualsNullSafe(), ComputeChanges()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), ProductionItemInfo(), Perpetuum.Services.ProductionEngine

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), Update(), if(), Perpetuum.Host

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, DeleteByID(), IRobotTemplateRepository

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, BuildPacket()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), OnValidate(), if(), ItemTemplate()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, Perpetuum.Selectors, GetNext()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadFromClone()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo(), IsDefinitionMatching()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Convert(), Perpetuum.Converters

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, AccountGetTransactionHistory(), HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, ToString(), Perpetuum.Collections.Spatial, Cell()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelMyList()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, if(), Init()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), foreach(), Perpetuum.Services.Sparks, Get()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, ILogger, Log()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, ProductionServerInfo(), HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, GiveExtensionPointsToAccounts(), foreach(), InformAffectedCharacters(), if()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, return(), CompareTo()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), ArgumentOutOfRangeException(), catch()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, OnNext(), GameTimeObserver()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, DoSummon(), SetStartCore(), PBSEgg(), if()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), ModuloBasedSelector(), Perpetuum.Selectors

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty(), CalculateValue()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfoFlushCache

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Perpetuum.Services.Sessions, Contains(), Get(), ISessionManager

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), Perpetuum.Services.Relay, ILoginQueueService

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionData()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), IBuilder, Perpetuum.Builders

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), foreach(), OnBuild()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), Perpetuum.Items.Templates, OnBuild(), Create()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), GetEnumerator(), Add(), Remove()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), SendWelcomeMail(), if(), MailEventReport()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListAgents()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), Perpetuum.Services.Looting, PinToString()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), DefaultLogEventFormatter, Perpetuum.Log.Formatters, Format()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), Perpetuum.Zones.PBS, NodeAttackedEventArgs()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), Perpetuum.Services.Standing, StandingLogEntry

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), SetPauseInFacility(), NotifyClient(), foreach()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), TryGetPlayer()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), if(), Perpetuum.AdminTool.Packages

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), if(), HarvestLogHandler(), WriteHarvestLogToSql()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, ZoneMoveUnit(), HandleRequest()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), OnIsLoadingChanged(), if(), foreach()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), Perpetuum.Units.UnitProperties, OnAfterPropertyChanging()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), CalculateValue()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Update(), Start(), Perpetuum.Zones.Movements

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), CalculateValue(), Perpetuum.Items.Ammos

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, MailNewCount, HandleRequest()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), for(), if(), MineralExtractor()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), GetCommandByText(), Perpetuum

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, Perpetuum.Services.TechTree, ToDictionary()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, Perpetuum.RequestHandlers.Socials, HandleRequest(), switch()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), ReturnToHomePosition(), if(), WriteLog()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), ISocialService, Perpetuum.Services.Social

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkTeleportList()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), StandingHistory()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Activate(), Paint()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase, HandleRequest()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDeselect()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnRepair(), OnAction(), switch()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), if(), IsCommandBotPrimaryLock(), CombatDrone()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, UseItem(), IUsableItem

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), TransferCredit(), Trade(), foreach()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, ChannelTalk(), HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString(), IndustrialValue()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneServerMessage

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, return(), if()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), Perpetuum.Services.ProductionEngine, if(), Factory()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Perpetuum.Network, Post()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, if(), LoadChassisBonusesAsync()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), if(), MiningAmmo()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), AlarmStart

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, BufferedLogger(), Log(), Dispose()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), while(), Perpetuum

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAll()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, switch(), GetArtifacts(), foreach()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, catch(), ICustomDictionary, GetDictionary()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SendProgressToPlayer(), if(), SpecimenProcessingSAP()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, HandleRequest(), ChannelList(), Perpetuum.RequestHandlers.Channels

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), ConvertTo(), GetAllByCorporation(), ToDictionary()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionForceEnd()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, ToString(), SpawnPortalMessage()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Perpetuum.Timers, if(), Update()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), IZoneUnitReader, Perpetuum.Zones.ZoneEntityRepositories

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, HandleRequest(), GetCommands

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), Perpetuum.AdminTool.Editing, ChangeApplier()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), if(), using(), NewItemRepository()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetExternalIPAddressResponseMessage(), if()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, Add(), GetRandom()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationTransactionHistory

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, Perpetuum.RequestHandlers.Markets, PerpetuumException(), HandleRequest(), using()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), ProxyBuilder(), Perpetuum.Builders

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRetreatProperty()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Update(), Perpetuum.Services.Weather, getWeatherState()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, AccountTransactionLogEvent(), ToDictionary()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, BuildCommand(), AccountTransactionLogger, Perpetuum.Accounting

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), NullLogger, Perpetuum.Log.Loggers

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), CreateHighScoreFromRecord(), if(), SendHighScoreToPlayer()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): Creature.cs, OnUnitTileChanged(), SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, foreach(), if(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, SetupEffect(), CreateAndConfigureRcu(), Perpetuum.Modules, if()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), Perpetuum.EntityFramework, if(), Clear()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGInfo()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), ToDictionary(), Perpetuum.Services.MarketEngine

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), Perpetuum.Zones.PunchBags, PunchBag

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), OnRemoved(), if(), Effect()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Perpetuum, Remove()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), foreach(), GetSuppliedItem(), ItemSupply()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), foreach(), if(), for()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), Update(), IsPresenceInSpawningState()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), catch(), Perpetuum.RequestHandlers, if()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeGetRegistrationInfo()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, HandleRequest(), LoadAccount(), SignInRequestHandler()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, SocialGetMyList, HandleRequest()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, Perpetuum.Zones.Environments, ToDictionary()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), Create(), OnNext(), OnDispose()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, HandleRequest(), Perpetuum.RequestHandlers, EPBonusEvent()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionLearntList, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentList

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, if(), IsMember()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, HighScore(), Perpetuum.Services.HighScores, ToDictionary()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, GetEnums, HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach(), GetJoinChannelData()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), InitSelector(), SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, return(), if(), BuildConstructionAmmoLoot(), GetByLevel()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), using()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), while(), if(), Perpetuum.AdminTool.Entities

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, Perpetuum.Host.Requests, ZoneRequest()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), ICorePumpHandler, Perpetuum.Zones.PBS, TransferToConnections()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, foreach(), Perpetuum.Zones.Scanning.Results, Build(), Create()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower, FeedWithItems()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), GetAlliedTurretsByPlayers(), GetGangMembersByGangId(), Perpetuum.Zones

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), Perpetuum.Zones.Terrains, ILayerAction

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, Open.Nat.Upnp, ResponseMessageBase(), GetNode()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), EPBoost, Perpetuum.Items

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, ChannelListAll(), HandleRequest()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), Perpetuum.Services.Sessions, DeselectCharacter()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, ChannelKick(), HandleRequest()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), UseItem, Perpetuum.RequestHandlers.Zone

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): IState.cs, Exit(), Update(), Enter(), AnonymousState()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), Perpetuum.Zones.Effects, ToDictionary()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange(), StripPartRefKeys()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), GetCapacityInfo(), ToDictionary()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), ProcessCreditPayments(), if(), AccountCreditHandler()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), MiningLogHandler(), foreach(), if()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorAdd(), HandleRequest()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), foreach(), if(), FleeAI()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Position(), Diagonal(), Contains()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), SendUpdateToOwner(), if(), CheckParentRobot()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, GetAll(), if(), VolunteerCEORepository(), PerpetuumException()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), ExplosionRadiusProperty(), MissileWeaponModule(), if()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners, Scan()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), GetEffects(), Perpetuum.RequestHandlers

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), TryAdd(), OnPropertyChanged(), catch()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), OnApplyingEffect(), SetupEffect(), if()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, CharacterCorporationHistory, HandleRequest()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayOpen()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, IRandomFlockSelector, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), ChannelBan(), Perpetuum.RequestHandlers.Channels

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), Create(), AnonymousEnlistmentNotification(), _onRollback()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): SeasonLeaderboardRewardRow.cs, SeasonLeaderboardRewardRow.cs, if(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), EntityEnvironmentDescription()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), Extension()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), Behavior(), NeutralBehavior()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Compute(), Perpetuum.Robots.EquipmentSets

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, foreach(), if(), DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), NotOfTypeHolder(), foreach(), if()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), OnAction(), if(), GetProbability()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), HandleRequest_old(), using()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), GetFromStructure(), ContainerHelper(), GetWithItems()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, Perpetuum.RequestHandlers, HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, GetResearchLevels()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, HandleRequest(), NewsCategory()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), IEntityVisitor, Perpetuum.EntityFramework

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, ArgumentNullException(), if(), GetObjectData()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage(), ToXml()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), SparkList(), Perpetuum.RequestHandlers.Sparks

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), ProductionDataAccess(), if(), GetDecalibration()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), GetResearchLevel(), foreach(), GetCalibrationDefault()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetState()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), ToHomeAI(), Update()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, HandleRequest(), Quit, Perpetuum.RequestHandlers

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), Perpetuum, return()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, if(), foreach()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, GetAvailablePoints(), AddAvailablePointsToDictionary(), UpdatePoints()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), GetOrThrow(), Perpetuum.Robots, Robot

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitUpdatePacketBuilder()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply, HandleRequest()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Factory(), Perpetuum.Zones.Terrains, Stop()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), NextRoundProduction(), Perpetuum.Services.ProductionEngine

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), return(), if(), Perpetuum

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Perpetuum, Check()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), WriteLog(), AttackHostile(), ToInactiveAI()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, Perpetuum.Accounting.Characters, SetCharacter(), SetInvolvedCharacter()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, ToDictionary(), Points()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentContainerInfo

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), if(), DoStrictDefinitionFlocks(), CreateAndAddFlock()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), GetNonPersistentArtifactIds()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IRequest, IZoneRequest

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), _characterFactory(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterListNpcDeath

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), Perpetuum.Data, IDataRecordStepper

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, GetThresholds(), Init(), GetSetIdsForDefinition()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), ContainerAccessChecker(), CheckAccess(), Visit()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, ToString(), FlockConfiguration()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), catch(), Perpetuum.Data

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), GenerateHeat(), OnGathererMaterial(), foreach()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), Perpetuum.Services.MissionEngine, for(), catch()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), IUnitVisibility, Perpetuum.Units

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.40
Nodes (5): Turret.cs, LockHostile(), Turret(), IsHostile(), if()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): SeasonTierRow.cs, SeasonTierRow.cs, OnSelectedPackageChanged(), if(), Perpetuum.AdminTool.Seasons

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, CleanExpiredThreats(), PseudoThreatManager(), lock(), foreach()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), catch(), Perpetuum.AdminTool.Data

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), ExtensionGetPointParameters(), Perpetuum.RequestHandlers.Extensions

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), SetWithAbsoluteExpiration(), Set(), return()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), DefaultItemPropertyModifiers(), Perpetuum.Items

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), MobileWorldTeleport(), CheckDeploymentAndThrow()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), AddProperty(), if()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), return(), HybridRobotBuilder()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, CorporationHandler(), ArgumentOutOfRangeException(), if()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, foreach(), Build()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), ExcavatorModule(), Perpetuum.Modules.EffectModules

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), LogTransaction(), ItemDeployer()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Fix(), Perpetuum.EntityFramework

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), ForceGrowWall(), WallBuilderModule()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), NPCCheckCondition

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), Visit(), ProductionComponentCollector()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), for(), if()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), if(), AppendPartStats()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SendMessageToAll(), SeasonRepository(), if()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, NullCoreRecharger, CoreRecharger

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), PerpetuumException(), ExtensionResetCharacter()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), Visit(), TradeItem()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), ApplyEffectToTargets(), if()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), EnvironmentalEffectHandler(), if()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), if()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), if(), switch()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), if(), Select()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), ModuleTemplate(), if()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), QuadTree(), if()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), SetBalance(), OnBalanceUpdating()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), if(), GenxyString()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Warning(), Log()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), if(), Flush()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SetAmmo(), SendAmmoUpdatePacketToPlayer()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), for(), foreach()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), RandomMission(), CheckForBrokenLinks()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), if(), Perpetuum.Zones.RemoteControl

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.LandMines, CanDeploy()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), if(), catch()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), if(), CharacterSocial()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), if(), CharacterSelect()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), if(), GetAll()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), CellCoord(), Equals()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), Equals(), if()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), if(), GetStandingServerEntityToPlayerHierarchy()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), OnThreatUpdated(), if()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), PackageItemPickItem(), if()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), DoConstruct(), CreateBeam()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), CharacterCreate(), PerpetuumException()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), if(), while()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), if(), OnUpdated()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), ExtensionRemoveLevel(), foreach()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), InitStateMachine(), ResetDynamicDespawnTimer()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, foreach(), Build()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, Perpetuum.EntityFramework, IEntityServices

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), OnUnitVisibilityUpdated(), UpdateUnitVisibility()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), IsPassed(), ShiftedConsumerTimer()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), if(), MissionFilter()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners, if()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), AddEffectModifier(), if()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), if(), SetGroundTypeWithCircle()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), RoamingState(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerEventArgs(), SensorJammerModule()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), Perpetuum.Accounting, GetByAccountTransactionType()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), TimedProcess(), Update()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), Enlist(), if()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), if(), RetreatCombatDroneAI()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), OnPropertyChanged(), ToString()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), if(), WriteLog()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), AddReactorInfo(), PBSReactor()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), Visit(), if()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), Perpetuum.Units, TryGetOptionalPropertiesForLooting()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), GetGangMembers(), if()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), RobotInventoryTemplate(), Create()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), RobotComponentTemplate(), if()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Update(), Perpetuum.Zones.Movements

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), RobotTemplate(), foreach()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), Multiply(), if()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSCheckDeployment

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, catch(), if()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), RebuildAvailableFields(), foreach()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), RandomWalkableAroundPositionFinder(), for()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), ToAggressorAI(), StationaryIdleAI()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), EscortCombatDroneAI(), if()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnAmountChanged()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, if(), BaseReown(), ReownDefaultStructure()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), CreateItem(), ItemHelper()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), WriteLog(), HomingAI()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), if(), RawSqlChange()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), PersistentArtifactGenerator(), if()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), foreach(), if()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2409 - "Entity (Community 2409)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2423 - "Entity (Community 2423)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateField.cs, AggregateField.cs

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2414 - "Entity (Community 2414)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2415 - "Entity (Community 2415)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2413 - "Entity (Community 2413)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2403 - "Entity (Community 2403)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2397 - "Entity (Community 2397)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2393 - "Entity (Community 2393)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2370 - "Entity (Community 2370)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2374 - "Entity (Community 2374)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2377 - "Entity (Community 2377)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2375 - "Entity (Community 2375)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2366 - "Entity (Community 2366)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2380 - "Entity (Community 2380)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2383 - "Entity (Community 2383)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2357 - "Entity (Community 2357)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, ProductionEnums.cs, Perpetuum.Services.ProductionEngine

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): LockState.cs, Perpetuum.Zones.Locking, LockState.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, UpnpConstants.cs, Open.Nat.Upnp

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2428 - "Entity (Community 2428)"
Cohesion: 1.00
Nodes (3): Open.Nat, PortMapper.cs, PortMapper.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2434 - "Entity (Community 2434)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): EntitiesViewModel.cs, if(), ReloadAsync()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, ProtocolType.cs, Open.Nat.Enums

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessLevel.cs, AccessLevel.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, Perpetuum.Zones.CombatLogs, CombatEventHandler.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

