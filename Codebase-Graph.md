# Graph Report - src  (2026-06-07)

## Summary
- 20436 nodes · 34510 edges · 2694 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `SetItemName` - 3 edges
2. `IWeatherService` - 3 edges
3. `TrashItems` - 3 edges
4. `SeasonRepository` - 3 edges
5. `RelocateItems` - 3 edges
6. `LootItemRepository` - 3 edges
7. `ILootItemRepository` - 3 edges
8. `ChangeAmmo` - 3 edges
9. `ListContainer` - 3 edges
10. `UnstackAmount` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ShutdownCancel(), Shutdown(), ZoneSetPlantSpeed(), ZoneSetPlantMode(), ZoneSetLayerWithBitMap(), JumpTo(), IsDevModeEnabled() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, if(), GetResistByDamageType(), CreateUnitWithRandomEID(), Create(), AcceptVisitor(), UnitEnterPacketBuilder() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, CreateFromRecord(), CreateAndSolveTargets(), ToDictionary(), SetRewardDivider(), SpawnRewardItems(), GetAffectedCharacters(), GenerateStructureHash() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckLearnedExtension(), AddToWallet(), GetHomeBaseOrCurrentBase(), GetHashCode(), GetGang(), GetZone(), GetWalletWithAccessCheck() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnEnterZone(), OnEffectChanged(), OnCellChanged(), OnBroadcastPacket(), OnAggression(), IsDetected(), HandlePlayerDeadAsync() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, TryCopyQuantityFromPrimaryLink(), TryCopyDefinitionFromPrimaryLinkedTarget(), ToDictionary(), SetLockedNpcEids(), ScanMineralRandomTarget(), KillRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, GetCharacterMembers(), GetByName(), Exists(), CheckMaxMemberCountAndThrowIfFailed(), CorporationLoggerFactory(), GetInfoDictionaryForMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, LootContainer(), IsInLootRange(), lock(), CanRemoveIfEmpty(), Build() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ToDictionary(), ScanContainerZoneTarget(), ScanMaterialEventInfo(), ReachPositionZoneTarget(), ReachPositionEventInfo(), LockUnitZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Dispose(), for(), parser(), ParsePosition(), Point(), Perpetuum.GenXY (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, if(), GetWallet(), for(), ExtensionSubscriptionStart(), AddExtensionPointWithBoosting(), AddExtensionPointsSpent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleReleaseLoot(), HandlePing(), HandlePutLoot(), HandleGetTerrainLockParameters(), HandleGetModuleInfo(), HandleGetMyRobotInfo(), for() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, FetchItemMissionTarget(), DrillMineralRandomTarget(), MassproduceRandomTarget(), LootRandomTarget(), MassproduceMissionTarget(), SpawnItemRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetAdditiveComponent(), foreach(), EndCalibrationProgramForge(), DoResearchKitMerge(), CreateWithRandomEID(), CalculateResultingPoints() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, GetCorporationRoleHistoryOneCharacter(), GetCorporationRoleHistory(), GetCorporationNameByMember(), InitCorporationLeave(), InformCorporationMemberTransferred(), CleanUpCharacterLeave() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CheckWallPlantingAndThrow(), CheckSlopeInRadiusWithBeams(), catch(), IsOfflineOnReinforce(), IsExpiringBaseOrEgg(), ValidatePBSNodePlacing(), OnPBSEggDeployed() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, CheckPrimaryQuantityAndThrow(), CreateTargetInProgress(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), PostLoadedAsConfigTarget(), LookUpSecondaryDefinitionOrSelectItem(), MissionTargetInProgressFactory(), Perpetuum.Services.MissionEngine.MissionTargets (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, ScaleComponentsAmount(), Reprocess(), return(), ResearchItem(), Refine(), RefineQuery(), RemoveFacility() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): Outpost.cs, AcceptVisitor(), HandleTakeOver(), GetSAPInfoDictionary(), GetSiteOwner(), Perpetuum.Zones.Intrusion, PublishSAPEvent(), SAPInfo() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, DoReinforceEndCheck(), default(), DoEnter(), GetReinforceCounterMax(), ForceDailyOffset(), foreach() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_Teleport(), AdvanceTarget_ScanUnit(), AdvanceTarget_SubmitItem(), AdvanceTarget_SummonNPCEgg(), AdvanceTarget_ScanMineral(), AdvanceTarget_ScanContainer(), AdvanceTarget_Research() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetPossibleMineralDefinitions(), GetMissionConstantValue(), GetPeriodicMissionIds(), GetMissionIdsByAgent(), LookUpGrindAmount(), ListMissionTypes(), IsTargetSelectionValid() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_research(), Visit_MissionTarget_pop_npc(), Visit_MissionTarget_prototype(), Visit_MissionTarget_reach_position(), Visit_MissionTarget_use_switch(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_use_itemsupply() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnUpdate(), OnRemovedFromZone(), OnLoadFromDb(), GetNetworkNodeRange(), GetBandwithLoad(), GetDebugInfo() (+30 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.05
Nodes (38): Market.cs, AutoProcessSellorders(), AddDevItemsToMarket(), AddCategoryToMarket(), AddOtherStuffToGammaMarket(), IsVisible(), IsOnGammaZone(), InsertVendorBuyOrder() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, ToVector2(), ToString(), TotalDistance3D(), IsTileChange(), IsInRangeOf3D(), IsNeighbouring2DInt(), GetEightNeighbours() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, if(), HandleException(), IdleState(), CreateFromCurrentAmmo(), CheckAmmo(), CheckCore() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, CamouflageUpdate(), ComputeHeight(), AddChild(), Perpetuum.Robots, OnLockStateChanged(), OnUpdate(), OnEnterZone() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, WriteParticipant(), WriteSuccessLogToSqlAllTargets(), WriteSuccessLogFirstEntry(), TrySnapToPeviousMissionStructureTarget(), SumRewardsFromTargets(), SubtractFetchItemsFromComponents(), ScaleTargets() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnCharacterSelected(), OnCharacterDeselected(), ISession, using(), SessionConnection(), SendMessage() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, IsAnyNodeOutsideOfNetworkRange(), IPBSConnectionHandler, INotifyConnectionModified, WriteLog(), Visit(), ToDictionary() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, Filter(), CreateTargetInProgress(), DeleteByStrucureEid(), UpdatePosition(), ToDictionary(), ToString(), UpdatePositionByStructureEid() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateStructuresMap(), CreatePlantsMap(), CreatePlayersMap(), CreateSlopeBitmap(), CreateIslandMaskMap(), CreateElectroPlantMap(), CreateGroundTypeMap() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, DecreaseRounds(), CheckOwner(), CreateCalibratedLine(), CountLinesForCharacter(), GetCalibrationTemplateDefinition(), GetLinesByCharacter(), GetLinesByFacilityEid() (+23 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, Perpetuum.Zones.NpcSystem, OnUpdate(), OnUnitTileChanged(), OnUnitLockStateChanged(), GetLockByPosition(), CanAddThreatTo(), GetActiveHostiles() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.13
Nodes (31): SeasonService.cs, SeasonService.cs, foreach(), DeliverObjectiveReward(), DeliverTierReward(), for(), SelectDailyPool(), SeasonService() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): Mill.cs, GetMaxRounds(), GetLinesList(), GetMaterialExtensionBonus(), GetFacilityInfo(), OnDeleteFromDb(), OnRemoveFromGame(), Perpetuum.Services.ProductionEngine.Facilities (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, TryJoinChannel(), ToDictionary(), DockingBase(), DockIn(), CreateStarterRobotForCharacter(), catch() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, PerpetuumException(), OnUpdate(), Perpetuum.Services.RiftSystem, SetLevel(), SetConfig(), SetDespawnTime() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendBool(), AppendArea(), AppendDouble(), ReadUShort(), ReadToEnd(), ReadString(), Peek() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): SeasonRepository.cs, GetParticipantRankings(), GetObjectives(), GetPackageItems(), AddActivityRate(), InsertRedeemableItems(), GetSetMemberDefinitions(), GetTiers() (+22 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.07
Nodes (30): Outpost.cs, SetProductionPoints(), using(), SetIntrusionOwnerAndPoints(), InsertProductionLog(), InsertIntrusionEffectLog(), InsertIntrusionLog(), RefreshEffectBonus() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, CollectProductionLevel(), ActiveEnergyState(), AcceptVisitor(), TryCollectCoreConsumption(), ToDictionary(), WarmupEnergyState() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetPercentageFromAdditiveComponent(), GetFacilityPoint(), GetMaterialExtensionBonus(), GetFacilityInfo(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, ProductionFacility() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, ValidateLock(), Update(), SetPrimaryLock(), AddLock(), Perpetuum.Zones.Locking, OnLockStateChanged() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, cast(), GetByMarket(), GetAllByDefinition(), GetByDefinition(), GetByCharacter(), Delete() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignments(), CancelWaitingTransportAssignment(), CharacterDeleted(), ContainerDestroyed(), DockingBaseKilled(), DeliverTransportAssignmentAsync(), GetRunningTransportAssignmentsByBaseEid() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, SpawnItemMissionTarget(), SubmitItemMissionTarget(), ScanUnitMissionTarget(), LootItemMissionTarget(), MassproduceMissionTarget(), LockUnitMissionTarget() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, Perpetuum.Zones.ProximityProbes, OnUpdate(), OnUpdateToDb(), UpdateVisibility(), ICharactersRegistered, IsRegistered(), Init() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, GetBandwidthUsage(), FeedWithItems(), ForceDailyOffset(), Perpetuum.Zones.PBS, ModifyConstructionLevel(), IsFullyConstructed() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvanceById(), if(), lock(), GetTargetInProgress_and_missionInProgressByTargetType(), StartAsync(), SendRunningMissionListAsync() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, StartVote(), Transfer(), SetVoteTopic(), CanDeleteVote(), AddRecruitedMember(), Leave(), IsMember() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleAuth(), HandleClosingSocket(), HandleClientUpdate(), WriteFQLog(), while(), UpdateLogout(), using() (+19 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetRegisteredCharactersFromDocument(), GetMyDocumentsToDictionary(), GetMyCorporationDocuments(), GetRegistered(), CheckRegisteredAccess(), CheckOwnerAccess() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Character.cs, if(), GetSocial(), GetWallet(), DeleteAllSpentPoints(), CharacterFactory(), CreateErrorMessage(), Character() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, EndProduction(), CancelProduction(), CreateWithRandomEID(), RemoveStorage(), return(), RealMaxSlotsPerCharacter() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Zone.cs, GetPlayer(), AddUnit(), Enter(), Start(), ToString(), Stop(), OnGangMemberRemoved() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, Perpetuum.Services.Channels, OnSessionAdded(), LeaveAllChannels(), Announcement(), while(), SetTopic(), Talk() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, UpdateEntry(), ToDictionary(), BulletinDescription, DeleteBulletin(), CountEntries(), CreateBulletinDescriptionFromRecord() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), TrashItems(), ToDictionary(), SetLogging(), SetItemName(), GetItemByDefinition(), for() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, return(), Serialize(), HasValue(), Deserialize(), GenxyConverter(), ConvertIntList(), ConvertExpandoObject() (+18 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, GetOrLoadParentEntity(), EnlistTransaction(), GetFullTree(), ClearChildren(), OnInsertToDb(), OnDynamicPropertiesUpdated(), OnDeleteFromDb() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, return(), PublishMessage(), OnRespawn(), OnSafeDespawn(), Perpetuum.Zones.NpcSystem, if() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, SetPause(), SendProductionEventToCorporationMembersOnCommitted(), return(), SendProductionEventToCorporationMembers(), GetByCharacter(), GetByCorporation(), Factory() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnStartTimeTextChanged(), OnRecurrenceGapDaysChanged(), OnStartTimeChanged(), OnNameChanged(), SeasonWizardViewModel(), TryParseHHmm(), Finish() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, IncrementPlayerScore(), IncrementScore(), IntrusionCorporationScore(), IsHostileFor(), GetPlayerInfo(), BuildSAPInfoPacket(), GetCorporationTopScores() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, LookUpSecondaryDefinition(), if(), Log(), GetDefinitionFromMissionItemsPool(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetPrimaryDefinitionFromItemPools(), SetSecondaryDefinitionFromMissionItemsPool() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, FindMissionInProgressByMissionGuid(), DecreaseBonus(), Factory(), CollectRunningGangMissions(), RemoveMissionInProgress(), ResetMissionInProgressCollector(), RunningMissionList() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, IPlantHandler, if(), GetNextArea(), GetNewArea(), GetInfoDictionary(), PlantHandler() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsExportingChanged(), OnObjectiveFilterChanged(), OnObjectivePropertyChanged(), OnSelectedTabIndexChanged(), QueueSaveLeaderboardReward(), QueueActivityRateSave() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), SetReinforceHandler(), SetOnlineStatus(), SendNodeUpdate(), SetPBSObjectHelper(), SaveHelpersToDb() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SelectPrimaryTarget(), IsValidAttackPosition(), Perpetuum.Zones.NpcSystem.AI, RunModules(), IsLockValidTarget(), GetValidLocks() (+16 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateRelatedProperties(), Update(), Perpetuum.Robots, RobotComponent(), ToDictionary(), MakeSlotFree(), IsUsedSlot() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, CleanUpOneSpot(), AccuracyInfo, CheckConditionsAroundPosition(), ArgumentOutOfRangeException(), while(), switch() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, GetAllMembers(), IsDeadAndExiting(), IsInRange(), if(), SpawnState(), SetSpawnDelay() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, VisitUnitLock(), using(), VisitLock(), VisitTerrainLock(), PerpetuumException(), ModuleAction() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, IsValidAttackPosition(), IsAttackable(), IsLockValidTarget(), InitSelector(), UpdateHostile(), WriteLog(), return() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, SetPassword(), PinnedAnnouncement(), SetMemberRole(), Perpetuum.Services.Channels, Talk(), SetTopic() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetMyOpenVotes(), EvaluateVote(), DeleteVote(), CreateVoteDescriptionFromRecord(), ToDictionary(), Perpetuum.Groups.Corporations (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, SubmitItemToKiosk(), Perpetuum.Services.MissionEngine, ResetMissionHandler(), SignalParticipationByLocking(), TryGetLinkedTargetOrderForContainer(), Update(), while() (+15 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, Perpetuum.Services.MarketEngine, MarketHandler(), TryGetDockingBaseEidForMarketEid(), select(), HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GetLock(), ForceUpdate(), GenerateHeat(), GetBeamType(), UpdateRelatedProperties(), Unequip(), ToDictionary() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyHighwayEffect(), AddInCombatWith(), ApplyEffect(), UpdateVisibility(), using(), UpdateCombat(), DieAndDropLoot() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsurance(), foreach(), GetCorporationInsurances(), GetConditions(), SendEmptyCorporationInsuranceList(), RemoveAll(), IsPrivateInsured() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetSlotExtensionBonus(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), GetFacilityInfo(), GetMaterialExtensionBonus(), StartResearch(), ResearchLab, ResearchQuery() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CheckAccessAndThrowIfFailed(), AddLogEntry(), catch(), AddItem(), using(), TryFindContainerRoot(), ToDictionary() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, OnExpired(), OnUpdated(), SetValue(), InitValus() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, OnLayerAreaUpdated(), Notify(), IntersectsWith(), OnAreaUpdated(), TerrainUpdateInfo(), Perpetuum.Zones.Terrains (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, foreach(), EndProductions(), EndProduction(), ForceEndProduction(), IsProducible(), InitLoadFacilities(), if() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, ToDictionary(), TryCollectCoreConsumption(), PostCoreSubtract(), OnWarmUpCycle(), PBSEffectNode(), Perpetuum.Zones.PBS.EffectNodes, OnUpdate() (+14 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, ResetMissionDataCache(), MissionDataCache(), InitPossibleMinerals(), PerpetuumException(), switch(), InitMissionConstants(), if() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeChassis_Click(), NewRobotDialog(), InitializeComponent(), Perpetuum.AdminTool.Views, PickPrototypeCategory_Click(), PickPrototypeAttribute_Click() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, Perpetuum.Accounting, UnlockEpAndReset(), PackageGenerateAll(), InsertPenaltyPoint(), GetWallet(), IAccountManager (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, return(), Perpetuum.Zones.PBS, IEnergyState, IEnergyStateFactory, Init(), WarmUpCoreUserNodeState(), VisitActiveState() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, Perpetuum.Zones.Terrains, GetRandomIslandPosition(), GetPlantPositionsInArea(), GetRandomPassablePosition(), UpdateNatureCube(), while(), updater() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_use_itemsupply(), Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_kill_definition() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EconomyInsuranceRepository(), AutoMarketRepository(), ClearChanges(), CommitAsync(), EconomySinkRepository(), EconomyRepository(), EquipmentSetRepository() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetConstructionRadius(), AddThreat(), AddEffectsDebugInfo(), GetBlockingRadiusOrDefault(), GetMiniDebugInfo(), GetCycleTimeMs(), GetCoreTransferred() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, GetOrCreateMissionInProgressCollector(), foreach(), CheckBonusExpire(), GetOrAddBonusCollector(), using(), SpawnStartItemsForConfigMissions(), UpdateExpiredMissions() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): Item.cs, Perpetuum.Items, Item, Initialize(), OnPropertyChanged(), UpdateRelatedProperties(), StackToOrThrow(), UnstackAll() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, Init(), DropLootToZoneFromBase(), Factory(), GetUpdateDictionary(), TakeOver(), using(), Perpetuum.Zones.PBS (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, var(), if(), return(), Perpetuum.AdminTool.Export, ExportAsync(), AddTiersAsync() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, SendNodeUpdate(), Perpetuum.Zones.PBS.Turrets, OnUpdateToDb(), OnRemovedFromZone(), ToDictionary(), TryCollectCoreConsumption(), OnDead() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): Channel.cs, Perpetuum.Services.Channels, IsOnline(), Equals(), foreach(), CreateNotificationMessage(), SetPassword(), SetId() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, Exception(), FindMissionOwnerByGuid(), FindIndustrialMissionGuidWithConditions(), ForEachTargetDoSomethingByType(), ArgumentOutOfRangeException(), using(), UpdateMissionStructure() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, FillModuleActivators(), Enter(), WriteLog(), Update(), ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GiveUpAssignment(), GiveToVolunteer(), Expired(), GetContainer(), ToString(), UpdateToDb(), ToDictionary() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, SubscribeLockEvents(), SetPrimaryLock(), UnsubscribeLockEvents(), Perpetuum.Robots, IsInLockingRange(), InitLockHander() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, OnCompleted(), GetPlayer(), HandleRequest(), GetContainer(), using(), SendClientMessageOnComplete() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, GetRemoteChannelByUnit(), foreach(), GetRemoteChannelByEid(), GetRemoteChannel(), UseRemoteChannel(), ReleaseRemoteChannel() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, foreach(), CreateBeam(), ConsumeAmmo(), DoHarvesting(), OnGathererMaterial(), if() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetBlockInfo(), Equals(), DamageWallOnTile(), foreach(), IsCloserThan(), GetPlantInfo(), GrowPlantOnTile() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToString(), SetMember(), ToDictionary(), RemoveMember(), CanKick(), CanInvite() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, if(), GetAllMappingsAsync(), GetExternalIPAsync(), GetGenericMappingAsync(), GetSpecificMappingAsync(), switch() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, foreach(), Build(), CanRemoveIfEmpty(), FieldContainer(), lock() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): Mission.cs, foreach(), CheckRequiredStandingsToOtherAlliances(), CollectMyTargets(), Filter(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, RandomMission() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, CreateActiveEnergyState(), AcceptVisitor(), OnOnlineStatusChanged(), OnDead(), OnConnectionDeleted(), OnEnterZone(), TryCollectCoreConsumption() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, GetSteamIdAsString(), DateTime(), GetSteamId(), SteamEncryptedAppTicket_BDecryptTicket(), if(), ISteamManager (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, CheckEnablerExtensionsAndThrowIfFailed(), catch(), StackMany(), Unpack(), SendErrorMessageToOwner(), UnpackMany() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, while(), SendToCharacter(), SendToClient(), SendToAll(), SendToCharacters(), SendByCorporationRole() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, InsertGammaPlasmaOrders(), Init(), if(), GetMaxReactorPlasmaPrice(), RemoveItemsByCategoryFlags(), Perpetuum.Services.MarketEngine (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, InsertPBSLog(), GetCapsuleDefinitionByPBSObjectDefinition(), HandleDockingBaseDead(), if(), WaitForLootGenerator(), PushPlayersFromPosition(), return() (+11 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, DoDespawnAction(), ApplyDespawn(), SendMessage(), Perpetuum.Services.Strongholds, OnPlayerExitZone(), SendEntryMessage() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, Cancel(), BuildPartItems(), BuildRobotItems(), BuildSummary(), SeedTranslations(), SaveAsync(), OnCloneSourceChanged() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, DespawnStrategy(), Cancel(), CancellableDespawnHelper(), Create(), RemoveDespawnEffect(), if() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Init(), GetBonusTimeMultiplier(), GetKey(), GetBonusTimeSeconds(), if(), Timeout() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): Npc.cs, AcceptVisitor(), using(), UpdateUnitVisibility(), return(), ShouldFlee(), Tag(), OnEnterZone() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, RemoveNode(), OnNodeUpdated(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), GetNodesWithinRange(), for(), GetNode() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Update(), ToString(), UpdatePresence(), foreach(), AddConfigs(), OnPresenceExpired() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, WriteLog(), ToHomeAI(), ToGatheringIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI, return() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, HandleMessage(), for(), GetStateMessage(), GetOutpostName(), foreach(), UpdateState() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipants(), AddParticipant(), WithOutpost(), Perpetuum.Services.EventServices.EventMessages, StabilityAffectBuilder(), StabilityAffectingEvent (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), ILootItemRepository, GetByDefinition(), DeleteAll() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToFixedFloat(), SplitIntoChunks(), ToBool(), ToByte(), while(), unchecked(), RotateRight() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, SetPlant(), PlantInfo, return(), SetGroundType(), IsWallInLastFewStates(), IsHealthOnMaximum() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddTechTreeAsync(), AddItemResearchLevelsAsync(), AddEntityDefaultsMergeAsync(), AddEnablerExtensionsAsync(), AddPrototypesAsync(), while() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, FileSystem(), AppendAllText(), CreateDirectory(), Exists(), CreatePath(), ReadAllBytes() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, OnTargetComplete(), IZoneMissionTarget, Log(), OnPresenceExpired(), IsInSameGang(), IsEveryNTurn(), GetAttachedDisplayOrderForNpc() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithEmpty(), WithOk(), WrapToResult(), WithException(), ToClient(), ToAll(), ToCharacter() (+10 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, IsEmpty(), if(), GetByDefinition(), GetAll(), Update() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, Backtrace(), AStarFinder(), AStarLimited(), GetNeighbors(), for(), foreach() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Perpetuum.Zones.NpcSystem.AI, HasLineOfSight(), IsValidSupportPosition(), HasScreeningFriendly(), ToAggressorAI(), ScoreCandidate(), SelectSupportTarget() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetFirstLevelChildrenByOwner(), GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildren_(), GetChildrenCount(), GetChildByDefinition(), LoadTree() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetAdditiveComponent(), foreach(), catch(), return(), GetRepairPrice(), if() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): Container.cs, Save(), using(), catch(), AddItem(), AddLogEntry(), if(), GetItem() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, ITerraformingOperation, GetSlopeFromBuffer(), for(), VisitSingleTileTerraformingOperation(), VisitLevelTerraformingOperation(), while() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, AcceptVisitor(), ActiveCycleWork(), if(), Enter(), GetKickStartCoreRatio(), GetCoreDemand(), WarmUpCycleWork() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, RemoveRow(), TranslatedName(), Perpetuum.AdminTool.ViewModels, TryAddNew(), OpenNewItemDialogAsync(), OnSelectedCategoryNodeChanged(), OnIsLoadingChanged() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitRandomMission(), SelectRewards(), MissionStandingChangeCalculator(), MissionRewardItemSelector(), Perpetuum.Services.MissionEngine.Missions, Init() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, StringFormatMethodAttribute(), PublicAPIAttribute(), UsedImplicitlyAttribute(), PathReferenceAttribute(), MeansImplicitUseAttribute(), LocalizationRequiredAttribute() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, using(), UseLotteryItem(), LogRandomItemCreated(), if(), LogOpen(), LogActivation() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, ReserveComponents_noSQL(), ProcessComponentRequirement(), ProductionLogInsert(), ProductionLogList(), LoadStorageEid(), InsertProductionComponentsForRobotComponent(), LoadAllLiveFacilityEids() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, OnAction(), RemoteControllerModule(), HasFreeBandwidthFor(), GetSpawnPosition() (+9 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, GetFiles(), CreateDirectory(), Exists(), CreatePath(), ReadAllLines(), MoveFile() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, Perpetuum.Zones.RemoteControl, OnUpdate(), OnUnitLockStateChanged(), Kill(), OnAggression(), UpdateVisibility() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnBeforeRemovedFromZone(), OnUnitLockStateChanged(), IsHostileFor(), IsHostile(), Save(), Perpetuum.Zones.RemoteControl (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ReadAsMany(), LogInfo(), LogWarn(), Open.Nat.Utils, WhenAny(), string(), WhenAll() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, DoUpdate(), GetHashCode(), foreach(), Equals(), ReferenceEquals(), PlayerTimeout() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextDouble(), if(), NextByte(), NextBytes(), return(), using() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetMissionSpotsFromUnitsOnZone(), CreateFromSpot(), FromRecord(), GetAmountByType(), CountSelectableSpots(), switch(), Save() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, Rent(), Perpetuum.Groups.Corporations, OnCreateTerraformProject(), ReadBody(), WriteBody(), SetRegistration(), UpdateOwnerToSql() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetValidModifyInfo(), GetMarket(), if(), ReturnMarketItem(), PayBackBuyOrder() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Init(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_massproduce() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, using(), UpdateProperty(), switch(), OnAction(), Perpetuum.Modules, OnGathererMaterial(), catch() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, GetNpcLootInfos(), foreach(), GetIntrusionLootInfos(), GetFlockLootInfos(), Perpetuum.Services.Looting, LootGeneratorItemInfo() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, PerpetuumException(), Perpetuum.Containers, GetItems(), IsDeleteAllowed(), OnDeleteFromDb(), VolumeWrapperContainer, SetRandomName() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): Flock.cs, for(), FlockFactory(), Update(), ToDictionary(), SpawnAllMembers(), switch(), SpawnOriginSelector() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): Market.cs, using(), SeasonActivityEvent(), MarketTaxHelper(), return(), PayOutToSeller(), IsPlayerControlledMarketTax(), GetTaxChangeLogger() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, CollectCoreConsumption(), CleanUpState(), GetTargetUnits(), if(), Enter(), Exit() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, catch(), using(), while(), OnGathererMaterial(), GenerateHeat(), if() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, FindRelicPosition(), for(), DoGetRelicListDictionary(), foreach(), RefreshBeam(), if() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, if(), RegisterCreator(), foreach(), DrawPixels(), for(), DrawStringTopLeft(), DrawNpcPresencesOnGraphic() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionListAsync(), Start(), Update(), ServerAddsParticipant(), RunningMissionList(), MissionStartFromFieldTerminal() (+8 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetHealth(), SetRepackaged(), SetQuantity(), LootItem(), LootItemBuilder() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ExpiringPresence(), ClearFlocks(), DynamicPresenceExtended(), DynamicPresence(), OnFlockRemoved(), if() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), GetActiveReinforcments(), GetNextWave(), GetHomePos(), FindSpawnPosition() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, SpawnPlants(), SetBlockInfo(), RenewMaterial(), SetPlantInfo(), KillOnDistance(), GrowPlants(), ForEachInCube() (+8 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, if(), GetActiveReinforcments(), GetNextWave(), GetHomePos(), CheckReinforcements(), CleanupAllAttackers() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, catch(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnRowPropertyChanged(), OnSelectedRowChanged(), SaveAll(), RemoveSelected() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), UpdateState(), Perpetuum.Services.EventServices.EventProcessors, GetStateMessage(), HandleMessage(), IsUpdatable(), BuildChatAnnouncement() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, PutInt(), if(), Packet(), Perpetuum.Zones, AppendByte(), AppendLong() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), while(), GetFirstLevelChildren_(), BuildTreeFromList() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Perpetuum.Services.Relics, RollNextSpawnTime(), Stop(), Start(), FindRelicPosition(), catch(), IsValidPos() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, switch(), UnlockedSpark(), GetUnlockedSpark(), GetActiveSparkId(), GetSpark(), DeactivateSpark(), ActivateSpark() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, TryAddNew(), ValidateGenxy(), RobotTemplatesViewModel(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RemoveRow(), CanExport() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, Dispose(), WriteArray(), WriteDecimal(), ToString(), writeAction(), WriteLong(), WriteFloatBytes() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, Perpetuum.AdminTool.Seasons, LoadTop10LeaderboardAsync(), LoadObjectiveCompletionAsync(), LoadAllSeasonsAsync(), LoadAvgPointsPerDayAsync(), LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), exceptionFactory(), Guard(), Equals(), ThrowIfNullOrEmpty(), ThrowIfFalse() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule(), AcceptVisitor(), AddProperty(), switch(), Perpetuum.Modules, UpdateProperty() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, ApplyFieldEffect(), foreach(), CheckDeploymentAndThrow(), ApplyEffect(), FieldStealthEffectGenerator(), SetDespawnTime() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, OnSubscribe(), GetCurrentWeather(), GetRandomWeather(), if(), GetNextWeather(), Subscribe() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Perpetuum.Zones.Effects, EnableModifiers(), Factory(), WithCorePerTick(), SetOwnerToSource(), SetSource(), SetType() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, SpawnRandomFlock(), Update(), RandomPresence(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSpawner(), OnUpdate() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnDiscardClick(), OnDeleteClick(), InitializeComponent(), if(), OnValidateClick(), OnSaveClick() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, Perpetuum.Services.Sparks.Teleports, SparkTeleportHelper(), CreateSparkTeleport(), Get(), DeleteAndInform(), DeleteAllSparkTeleports() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), RecalculateNowAsync(), OnIsRecalculatingChanged(), QueueSave(), Perpetuum.AdminTool.ViewModels, LoadAsync() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByType(), ProcessExpiredEffects(), Perpetuum.Zones.Effects, ProcessNewEffects(), RemoveEffectByToken(), GetEffectsByType(), EffectPropertyUpdateHelper (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): Gate.cs, ToDictionary(), Perpetuum.Zones.Gates, Save(), Rename(), PerpetuumException(), IsVisible(), IsHostileFor() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeleteTier(), BuildDeleteObjective(), BuildActivate(), BuildDeactivate(), BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, catch(), Perpetuum.Services.MissionEngine, InsertChunk(), LoadTerminalPositions(), MissionResolveTester(), Init() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, while(), if(), GetLayerTypes(), for(), HasFlag(), SetAll() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, RemoveFromZone(), Perpetuum.Services.Relics, OnUpdate(), OnRemovedFromZone(), IsAlive(), GetRelicInfo(), GetPosition() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, while(), TryDoOperationAndCheckAffectedBySlope(), lock(), HandleRequest_real(), Perpetuum.RequestHandlers.Zone, for() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Update(), while(), Start(), RemovePBSBase(), RefreshPBSFacility(), return() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), LoadDefinitionConfigs(), Init(), GetEnablerAndRequiredExtensions(), LoadAll(), GetAll() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitServiceFactory(), ZoneUnitService, RemoveUserUnit(), RemoveDefaultUnit(), Perpetuum.Zones.ZoneEntityRepositories, RemoveUnit() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), SetDespawnTime(), Perpetuum.Zones.Teleporting, OnEnterZone(), MobileTeleport(), OnUpdate() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, return(), RemoveSpecialCharacters(), Perpetuum, IsIPv4(), IsEmail(), IsNickAllowedForPlayers() (+7 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddLeaderboard(), SeasonActivate(), Perpetuum.Services.Channels.ChatCommands, SeasonDeactivate(), SeasonAddObjective(), SeasonCreate(), SeasonAddTier() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingRepository, DeleteNeutralStandings(), Delete(), InsertStandingLog(), GetStandingForCharacter(), InsertOrUpdate() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, ChannelMemberRepository, ChannelMember(), Delete(), Get(), Perpetuum.Services.Channels, GetAllChannelNamesByCharacter() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, OnSelectedRowChanged(), MatchesFilter(), OnRowPropertyChanged(), OnFilterTextChanged(), catch(), TryAddNew(), SaveAll() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, if(), GetAll(), Get(), Factory(), DeleteById(), CreateFromRecord() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, if(), GetFieldTerminalInfo(), FieldTerminal(), catch(), GetPublicContainer(), GenerateName() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, foreach(), for(), Delete(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, Update() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetActive(), if(), Perpetuum.Zones.Teleporting, SelectTypeByZones(), Factory(), Build(), UseTimeout() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPath(), RegisterDebugHandler(), ToString(), return(), PathFinderNodePassableHandler(), OnProcessNode() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): Egg.cs, Validate(), EndProgressBar(), CheckSummoners(), ClearSummoners(), Egg(), AcceptVisitor(), StartProgressBar() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DecorObjectsToDictionary(), SpreadDecorChanges(), SpreadDecorDelete(), UpdateDecorSql(), SetDecor(), SampleDecorEnvironment() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetDockingBaseEid(), AddNewCharacter(), DefaultCorporation(), GetDockingBase(), GetBySchool(), switch() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnVmPropertyChanged(), OnLanguagesChanged(), OnReloadClick(), OnRemoveSelectedClick(), OnSaveClick(), OnAddLanguageClick(), InitializeComponent() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SaveAll(), SuggestNextDefinition(), ReloadAsync(), ResolveName(), RemoveSelected(), OnSelectedRowChanged(), NpcLootViewModel() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, NormalizeNoise(), while(), switch(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, MineralNodeGeneratorBase(), IsKeepOutMaterial(), FindStartPosition() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Perpetuum.EntityFramework, TryGet(), ToString(), ToDictionary(), CalculateVolume(), GetByName() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, SpawnFlock(), Init(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, if(), foreach() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Position(), RelicSpawnInfoRepository(), RelicSpawnInfoReader(), RelicSpawnInfo(), if(), GetPosition() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, CreateSet(), AddMember(), AddThreshold(), ReloadAsync(), LoadSetDetailAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedSetChanged() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, SetRedeemed(), ToDictionary(), RedeemableItem(), LoadRedeemableItemById(), ListGoodiePacks(), Perpetuum.Services.Relay, GetNonRedeemedCampaignIds() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, foreach(), AddEffect(), CanApplyEffect(), OnZoneEffectRemoved(), if(), InitCollection() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, for(), CategoryFlagsMask(), while(), ToInt(), RobotTemplateEditorViewModel(), OnLegDefinitionChanged(), ReadModules() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), OnApplyEffect(), Init(), OnEffectChanged(), if(), EnergyStateFactory(), ActiveWork() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): Area.cs, AddBorder(), GetPositions(), GetHashCode(), FromRectangle(), GetOffset(), ForEachXY(), ToString() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), AddProperty(), CalculateCleanDamages(), WeaponAmmo, UpdateCleanDamages(), Perpetuum.Modules.Weapons (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, switch(), PerpetuumException(), Perpetuum.Modules.Terraforming, SimpleTileTerraformingOperation(), OnAction(), if() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), ToHomeAI(), ToAggressorAI(), FindCoverPosition(), Enter(), Exit(), Point() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Perpetuum.Groups.Alliances, IsCorporationMember(), if(), LoadCorporationsFromDb(), IsMember(), return() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, CreateRelicInfoFromRecord(), RelicInfo(), SetPosition(), ToDictionary(), Perpetuum.Services.Relics, GetLevel() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, foreach(), EscalatingFlocksReader, EscalationInfo, EscalatingPresenceFlockSelector(), if(), GetMaxLevelForPresence() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository, if(), USING(), TierDistributionRow(), public(), return(), ObjectiveCompletionRow() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, if(), for(), GrowingPresence(), foreach(), CreateAndAddFlock(), OnWaveSpawn() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, LoadUnit(), GetTrainingDockingBase(), LoadUnitOrThrow(), GetStationService(), foreach(), GetPublicContainer() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, OnGangMemberRemoved(), RemoveMember(), Perpetuum.Groups.Gangs, JoinMember(), PerpetuumException(), GangManager() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, ToDictionary(), StandingInfo(), TryGetStanding(), WriteStandingLog(), ReloadStandingForCharacter(), GetStandingsList(), GetStandingLogs() (+6 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Factory(), ArgumentOutOfRangeException(), DisplayMissionSpotsProcess(), CollectMissionSpots(), DoBeams(), Update() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Perpetuum.EntityFramework, LoadByOwner(), Insert(), LoadTree(), LoadRawTree(), GetFirstLevelChildrenByOwner(), CreateEntityFromRecord() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, switch(), TrainingExitStrategy(), if(), Factory(), foreach(), HardcodedLookUp() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, AddEffectModifier(), OnAction(), ConsumeAmmo(), if(), CalculateValue(), MiningProbeAccuracy() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), SpawnRequiredComponentsAdmin(), ToString(), ToDictionary(), GetRequiredComponentsInfo(), Factory(), Perpetuum.Services.ProductionEngine (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), NofRunningMissions(), RemoveMissionInProgress(), IsMissionCurrentlyRunning(), Perpetuum.Services.MissionEngine.AdministratorObjects, MissionInProgressCollector (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadCorporationInfo(), LoadAll(), LoadAllianceRaces(), IsAllianceDefault(), GetPureCorpsByAlliance(), GetMegaCorporationEids(), GetByAlliance() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorDelete(), Perpetuum.Zones.Decors, SampleDecorEnvironment(), InsertDecorSql(), SpreadDecorChanges(), Initialize(), foreach() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateBeam(), builderAction(), CreateAlignedDebugBeam(), CreateBeams(), SendBeamsToPlayer() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): Position.cs, IsInRangeOf2D(), GetUlongHashCode(), if(), GetRandomPositionInRange2D(), for(), Position(), Point() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, CheckState(), catch(), FindSpawnPosition(), CheckMessage(), CleanupAllAttackers(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, PackagesViewModel(), OnFilterTextChanged(), LoadSelectedDetailAsync(), OnSelectedPackageChanged(), NewPackage(), DeletePackage(), AddItem() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, switch(), if(), IsAnyRole(), Perpetuum.Groups.Alliances, return(), GetAllRoles() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, Update(), Perpetuum.Zones.Terrains, if(), TerrainUpdateNotifier(), GetVisibleArea(), UpdateHolderCell() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, GetItemInfo(), GenerateSpecimenProcessingItemList(), IsInRangeOf3D(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), SubmitItem(), UpdateOrDeleteItem() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, WriteCommandsToFile(), TerrainFactory(), TryInitUpnp(), using(), WaitForStop(), SteamManager(), Perpetuum.Bootstrapper (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsAny(), foreach(), GetCategoryFlagsTree(), GetCategoryFlagsMask(), CategoryFlagsExtensions(), while() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, CreateArea(), IsWalkable(), GetPosition(), GetPassablePositionFromDb(), if(), GetZ() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, TryAddNew(), SaveAll(), OnRowPropertyChanged(), MatchesFilter(), OnFilterTextChanged(), catch(), ResolveSpawnName() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, SetLoots(), ToDebugDictionary(), PopRelic(), RemoveFromZone(), SetAlive(), IsAlive() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, OnIsLoadingChanged(), EconomyMarketHealthViewModel(), catch(), if(), foreach(), RefreshAsync() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverAsync(), NatDiscoverer, foreach(), NatDeviceNotFoundException(), if(), DiscoverDevicesAsync() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), UpdatePseudoThreats(), CallingForHelp(), AddThreat(), AddBodyPullThreat(), RemovePseudoThreat(), if() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Shutdown(), Perpetuum.Host, if(), SendStateToAll(), SendToAll(), HostShutDownManager() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Update(), Start(), while(), Stop(), RunAction(), if() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteMailToTargets(), WriteToOutbox(), Perpetuum.Services.Mail, return(), catch(), NewMassMailCount() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, if(), AcceptVisitor(), CheckTargetForForgeAndThrowIfFailed(), CalibrationProgram(), ToString(), OnInsertToDb() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Subscribe(), Unsubscribe(), Perpetuum.Reactive, Create(), if(), OnError() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), lock(), Perpetuum.Robots, ProcessOverheat(), OverheatHandler(), if() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, OnProcessOutputPacketData(), Dispose(), IsConnected(), fixed(), OnDisconnected(), ReceiveCallback(), StartSending() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnApplyingEffect(), foreach(), if(), OnAction(), ItemPropertyModifier(), Perpetuum.Modules.RemoteControl (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, HandleRequest(), CheckContainerType(), GetFieldTerminal(), CheckFieldTerminalRange(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadAgeBucketsAsync(), if(), EconomyMarketHealthRepository(), while(), Perpetuum.AdminTool.Economy, return() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, AnalyseReceivedResponse(), while(), Search(), RaiseDeviceFound(), foreach(), Open.Nat.Discovery (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, FindPassablePointInRadius(), DoAoeDamage(), CheckLinearPath(), DoAoeDamageAsync(), using(), UpdateCorporation(), IsValidPosition() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, Perpetuum.AdminTool.Views, if(), Close(), NewItemDialog(), InitializeComponent(), PickPrototypeCategory_Click() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, using(), LockOrUnlockZoneLayers(), SendMessageToAll(), SwitchZoneDegrade(), if(), HandleLocalRequest(), ChatCommand() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Cancel(), BuildSummary(), NewItemDialogViewModel(), foreach(), InitializeAsync(), nameof(), LoadCloneAsync() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): Area.cs, FromRadius(), Distance(), Equals(), for(), Contains(), Slice(), SqrDistance() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, using(), Update(), NullMineralNodeRepository, GetAll(), foreach() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Remove(), OnConnectionAccepted(), OnSessionRsaKeyReceived(), Perpetuum.Services.Sessions, OnSessionDisconnected(), IsOnline(), switch() (+5 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, if(), foreach(), catch(), return(), InitRelayManager(), InitGame(), ReleaseAllUpnp() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), if(), InitializeComponent(), PresencesView(), OnSaveClick(), OnShowFlocksClick() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), if(), GetCorporationHangarRentInfo(), GetParentDockingBase(), Perpetuum.Containers, PerpetuumException() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), Remove(), if(), GetMostValuableTarget(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueManager (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithAllDamageTypes(), DamageInfo(), foreach(), IDamageBuilder, Perpetuum.Modules.Weapons, Damage(), Build() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetAllActivePresences(), GetActivePresence(), for(), Perpetuum.Zones.NpcSystem.SapAttackers, HasActivePresence(), if() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), ToVector2(), Perpetuum, return(), IsInRange(), OffsetInDirection(), DirectionTo() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, OnSave(), Init(), PBSTerritorialVisibilityHelper(), Perpetuum.Zones.PBS, NetworkMapVisibility(), SetNetworkVisibleOnTerritoryMap() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, ToDictionary(), OnUpdate(), Perpetuum.Zones.PBS.ProductionNodes, OnEnterZone(), IsContributing(), GetLevelIncrease(), TryCollectCoreConsumption() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TargetSelectionValidator(), ITargetSelectionValidator, LoadAllValidators(), IsTargetSelectionValid(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ValidateSelectedPoints() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToString(), OnFlockNpcCreated(), ToDictionary(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, Update(), CreateFlock() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), RelocateItems, HandleRequest(), if(), CheckContainerType() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Update(), Start(), TakeSnapshotAsync(), TakeSnapshot(), Stop(), Init() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, Perpetuum.Zones, GetUnits(), GetUnitsWithinRange2D(), IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), IsUnitWithCategoryInRange(), UpdateUnitRelations() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByName(), GetByCategoryFlags(), GetByEid(), GetDefinitionsByCategoryFlag(), IEntityDefaultReader, TryGet() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, HandleRequest(), if(), UnstackAmount, using(), catch() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, Perpetuum.Items.Templates, if(), GetRandomIndustrialNpc(), GetStarterMaster(), GetRelatedTemplateOrDefault(), GetRelatedTemplate() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyCycleTime(), GetParentRobot(), ModifyFalloff(), ModifyOptimalRange(), if(), GetOrLoadParentEntity() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Perpetuum.Zones.PlantTools, OnUpdate(), IsMedicineLeft(), Initialize(), Kill(), OnEnterZone(), GetWallHealerRadius() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, IsHostilePlayer(), IsDetected(), IsHostileFor(), AcceptVisitor(), HasCommandBotPrimaryLock(), UpdateUnitVisibility(), OnUpdate() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, if(), FromRecord(), CollectMyMissions(), foreach() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, Perpetuum.Groups.Gangs, IGangManager, GetGangByMember(), JoinMember(), GetGang(), SetRole() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, RemovePlayer(), GetQueueInfoDictionary(), ProcessQueue(), Perpetuum.Zones, QueueItem, ProcessQueueAsync(), Factory() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), IsLocalRadiusClearForBase(), foreach(), FindSpawnPosition(), CheckTimer(), SetSpawnDelay(), NextWaveReady() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteMember(), BuildDeleteThreshold(), BuildDeleteSet(), RawSqlChange(), BuildRenameSet(), BuildInsertSet() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, UnregisterMapping(), GetExternalIPAsync(), for(), GetAllMappingsAsync(), Touch(), RegisterMapping(), ReleaseAll() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToString(), Perpetuum.Items, ToDebugString(), ToDictionary(), ToPropertyModifier(), ItemProperty() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, SetFlag(), OnArmorChanged(), Perpetuum.Units, ToString(), return(), HasFlag() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, foreach(), IMineralConfiguration, if(), return(), MineralConfiguration, ReadAll() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetExtensionPrerequireTree(), GetRequiredExtensions(), GetPrerequiredExtensionsOf(), GetExtensionsByAggregateField(), GetExtensionIDsByName(), GetExtensionByName() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), DeleteMail(), ListUsedFolders(), ListMails(), SendWelcomeMailExitTutorial(), OpenMail(), SendWelcomeMailBeginTutorial() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdatePlayerVisibility(), IsVisible(), IsInRangeOf3D(), Perpetuum.Units, IsDetected(), GetVisibleUnits(), foreach() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, CorporateHangarFolder, AddItem(), AcceptVisitor(), SetLogging(), Perpetuum.Groups.Corporations, return() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): AutoMarketRepository.cs, LoadPricingTraceAsync(), RefreshNowAsync(), LoadOrdersAsync(), Perpetuum.AdminTool.AutoMarket, LoadTradeListAsync(), LoadGatherBreakdownAsync(), foreach() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, GetConstructionRadius(), catch(), CheckDefinitionRelatedConditionsOrThrow(), PerpetuumException(), OnEnterZone(), Perpetuum.Zones.PBS, OnSummonSuccess() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), IMessageSender, ICorporationMessageSender, SendToClient(), SendToAccount(), SendToCharacters() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), HandleRequest(), if(), CheckFieldTerminalRange(), CheckContainerType() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ToString(), IsExcluded(), IN(), Perpetuum.Services.RiftSystem, ICustomRiftConfigReader, GetPosition(), foreach() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, for(), FloodFill(), if(), GetCellCoordIndex(), GetCell(), GetCells() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Stop(), EnqueueLayerUpdates(), CancelLogout(), SendTerrainData(), ResetLogoutTimer(), SendPacket() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, Perpetuum.Data, RecordToDictionary(), ToInsertString(), RecordsToDictionary(), IsDBNull(), GetValue(), Contains() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, if(), using(), HandleRequest(), ChangeAmmo, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetLandMineEids(), Get(), Corporation, Create(), values(), GetProximityProbeEids() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), Perpetuum.StateMachines, StackFSM, Pop(), Push() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToString(), Perpetuum.Zones.PBS.Connections, ToDictionary(), return(), InsertToDb(), GetAsUnit(), Equals() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Point(), Perpetuum.Zones.Terrains.Terraforming, FeedbackTypeSelector, Factory(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), using() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry, SendDrawFunctionFinished(), SendBitmapFinished(), DrawOneCategory(), ArgumentOutOfRangeException() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Serialize(), Perpetuum.Services.Relay, IServerInfoManager, SaveServerInfoToDb(), PostCurrentServerInfoToWebService(), ServerInfoManager() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, ApplyEffect(), AcceptVisitor(), OnApplyingEffect(), if(), SetRenewRequired(), Perpetuum.Modules.EffectModules (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), Refinery, Refine(), GetMaterialMultiplier(), RefineQuery(), Perpetuum.Services.ProductionEngine.Facilities (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, EnqueueCompletionSource(), ClientConnection(), Connect(), SendHandshake(), OnReceived(), Perpetuum.Network (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetRegisteredCharacters(), GetMaxRegisteredCount(), GetProbeInfo(), SetDespawnTime(), SendDeviceCreated(), IsAllProbesVisible(), ReloadRegistration() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, GetAllByFacility(), Delete(), GetAll(), foreach(), ResumeProduction(), ProductionInProgress(), PauseProduction() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithSource(), WithTarget(), WithType(), WithState(), Perpetuum.Zones.Beams, Beam() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Use(), IsInAlarmSwitchRange(), Update(), OnUpdate(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), AcceptVisitor() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, GetEntityDefaults(), InfoBuilder(), HandleRequest(), if(), Build() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendPacket(), ResetLogoutTimer(), SendBeam(), Perpetuum.Zones, SendBeamIfVisible(), Stop() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, ToString(), for(), GetHashCode(), IsRoamingPosition(), while(), Distance() (+4 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToDictionary(), MissionReward(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChange(), MissionStandingRequirement(), FromRecord() (+4 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, Perpetuum.AdminTool.Economy, while(), LoadTotalNicAsync(), LoadTop10Async(), EconomyMoneySupplyRepository(), LoadIdleNicAsync() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), BlobHandler(), Update(), CalculateValue(), UpdateBlob(), Perpetuum.Zones.Blobs (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingLogs(), GetReputationFor(), WriteStandingLog(), IStandingHandler, TryGetStanding(), ReloadStandingForCharacter() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Insert(), GetAccessLevel(), GetAll(), Delete(), GetBySteamId(), return(), Update() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, CompareTo(), FindNextRoamingPosition(), foreach(), FindSpawnPosition(), while(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): Egg.cs, foreach(), BeginSummonState(), Enter(), AddSummoner(), Exit(), Summoner(), WaitForSummonersState() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): Presence.cs, if(), CreateAndAddFlocks(), AddFlock(), CreateAndAddFlock(), foreach(), OnFlockRemoved(), OnUpdate() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToString(), ToDictionary(), Perpetuum.EntityFramework, return(), TierInfo(), GetHashCode() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), if(), OnEnterZone(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, OnRemovedFromZone() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Update(), Perpetuum.Data, while(), ToDictionary(), InsertAndGetIdentity(), Insert() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, Perpetuum.Services.RiftSystem, GetMaxRifts(), GetForZone(), GetZoneConfig(), GetMaxLevel(), ZoneRiftConfigRepository() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TryInvokeStrategy(), TargetRandom(), TargetMostHatedOrClosest(), TargetWithinOptimal(), TargetPropagatedPrimary(), primaryLockSelectionStrategy(), CombatTargetSelectionStrategy() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnDiscardClick(), Perpetuum.AdminTool.Views, OnDeleteEntityClick(), OnPickCategoryClick(), OnSaveClick(), OnAddStatClick(), InitializeComponent() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Get(), Add(), Perpetuum.Units, GetUpdatedProperties(), OptionalPropertyChangeEventHandler(), OptionalPropertyCollection (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Save(), if(), Factory(), Perpetuum.Zones.CombatLogs, Log(), CombatLogger() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), Perpetuum.Zones.Intrusion, IntrusionHelper, foreach(), AddOwnerIncome(), DoSiegeCorporationSharePayOutAsync() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, AddThreat(), Perpetuum.Zones.RemoteControl, OnUpdate(), OnBeforeRemovedFromZone(), RemoteChannelDeactivated(), RemoveFromZone(), SetBandwidthUsage() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, Perpetuum.Services.Relics, if(), MakeRelic(), OutpostRelicManager(), GetNextRelicType(), FindRelicPosition() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, IsNeighbouring(), ComputeDistrict(), GetNeighbours(), GetHashCode(), FromXY(), while(), Perpetuum.Collections.Spatial (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), Start(), RemoveProcess(), IProcessManager, AddProcess(), if() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, IStandingRepository, InsertStandingLog(), Perpetuum.Services.Standing, GetStandingLogs(), DeleteNeutralStandings(), GetAll() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, GatheringIndustrialDroneAI(), if(), ReturnToHomePosition(), ToRetreatIndustrialDroneAI() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnReloadClick(), InitializeComponent(), if(), OnAddClick(), FlocksView(), while() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLogger(), TopicChanged(), MemberJoin(), ChannelLoggerFactory(), IChannelLogger, Log() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Update(), using(), SubmitMore(), Start(), IsPointWithinRange(), BoundingArea(), Factory() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): SAP.cs, SAPPlayerInfo(), using(), OnTakeOver(), SendSAPPlayerInfoPacketToPlayer(), AppendTopScoresToPacket(), foreach(), ExtendTimerOnce() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), LogEventBase(), Perpetuum.Log, GetLogEventRecords(), CorporationTechTreeLogger() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, ReadXmlResponse(), UpnpNatDeviceInfo(), switch(), for(), IsValidClient(), CreateUdpClients(), lock() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, SplittableLootGenerator(), Generate(), GetGenerators(), GetInfos(), if(), foreach() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Perpetuum.Items, ArgumentOutOfRangeException(), AddToDictionary(), Multiply(), NormalizeExtensionBonus(), AppendToPacket(), ToString() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, Perpetuum.Items.Templates, OnBuild(), OnValidate(), ItemsFromDictionary(), ModulesFromDictionary(), ItemScoreSum(), CreateFromDictionary() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, CreateActiveEnergyState(), TryCollectCoreConsumption(), ToDictionary(), PostCoreSubtract(), OnUpdate(), GetChargeAmount(), CreateWarmUpEnergyState() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, RemoveEffects(), if(), foreach(), Remove(), OnEffectChanged(), ContainsToken(), ContainsEffect() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch(), GetColorBySpotType(), WriteReportByType(), if(), DrawWorstSpotsMap() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToCompositeProcess(), Perpetuum.Threading.Process, ToAsync(), TimedProcess(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertInt(), ConvertFloat(), ConvertEnumerableStringObject(), converter(), foreach(), switch(), SerializeObject() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, CheckFacilitySlots(), CreateSystemStorage(), OnRemoveFromGame(), GetStorage(), InitConnected(), if(), GetPricePerSecond() (+3 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, OnAction(), if(), OnError(), NoxModule(), AcceptVisitor() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Perpetuum.Services.Channels, Update(), Delete(), Insert(), Get(), GetAllByCharacter() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CanTransfer(), AddMember(), CanPayOut(), CancelAllCorporationOrders(), return(), if(), LogTransaction() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, OnHandleMissionEvent(), HandleMissionEvent(), DropLootFromSecondaryDefinitionToZone(), if(), foreach(), ToString(), ZoneMissionTarget() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, IsInRange(), SendModuleStateToPlayer(), SendModuleErrorToPlayer(), ModifyValueByOptimalRange(), if(), GetLineOfSight(), HandleOffensivePVPCheck() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), foreach(), Perpetuum.Zones.Beams, OnSubscribe(), if(), Subscribe() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetEnumerator(), CharacterExtensionCollection(), GetAll(), foreach(), if(), Perpetuum.Services.ExtensionService (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Perpetuum.Services.MissionEngine.MissionStructures, ToString(), ToDictionary(), switch(), ContainerLocator, FromRecord(), DeleteFromDb() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, return(), GetTargetPlantType(), PerpetuumException(), Perpetuum.Zones.PlantTools, foreach(), while(), CountNonDiagonalPlants() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadRawmatLast30Async(), while(), Perpetuum.AdminTool.Economy, LoadNicOutLast30Async(), if(), LoadInsuranceCoverageAsync() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, GetHarvestedAmountPerCycle(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant(), Factory(), if(), return() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, foreach(), AddProcess(), AnonymousProcess(), CompositeProcess(), Update(), Stop() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), ScanItems(), if(), Visit(), ContainerScanner() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, GetOrAddHostile(), Contains(), Clear(), foreach(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasRole(), ClearRole(), GetRelatedRemoveAccess(), HasAllRoles(), GetHighestContainerAccess(), Perpetuum.Groups.Corporations, IsAnyRole() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigReader(), GetZoneRelicConfiguration(), GetZoneConfig(), RelicZoneConfig(), Perpetuum.Services.Relics, CreateRelicZoneConfigFromRecord() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Packages, BuildUpdatePackage(), BuildInsertPackageItem(), BuildInsertPackage(), BuildInsertPackageWithItems() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.18
Nodes (11): Module.cs, GetPropertyModifiers(), BuildModuleInfoPacket(), AcceptVisitor(), GetPropertyModifier(), UpdateProperty(), ToDictionary(), SimulateRobotPropertyModifiers() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnTestClick(), InitializeComponent(), OnCancelClick(), OnSaveClick(), if(), PwdBox_PasswordChanged() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), SampleEnvironment(), Tile, ToDictionary(), Position(), ListEnvironmentDescriptions(), CollectBlockingHeight() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ServerStart(), PerpetuumServerService2(), if(), ExecuteAsync(), Perpetuum.ServerService2, StopServer() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, DeleteMember(), Delete(), Update(), Get(), GetGangIDByMember(), GetAll(), Perpetuum.Groups.Gangs (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToHomeAI(), Update(), WriteLog(), ToAggressorAI(), FillModuleActivators(), ComputeRetreatDistance(), ComputeRetreatDestination() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Stop(), Start(), Update(), RefreshAsync(), if(), InsurancePriceRefreshService (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, FromDbDataRecord(), Equals(), Extension(), return(), ToDictionary(), Perpetuum (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, foreach(), RawSqlChange(), if(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), BuildStatChanges() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, CreateSocketsAndAddGateways(), foreach(), catch(), Discover(), Open.Nat.Pmp, PmpSearcher() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, HasDuplicateIngredients(), LoadFromClone(), if(), Perpetuum.AdminTool.NewItem, Initialize(), AddComponent() (+3 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), ExtensionPointActivator(), Ice(), Perpetuum.Services.MarketEngine (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, InitProperties(), Perpetuum.Robots, UpdateRelatedProperties(), GetPropertyModifier(), CheckCpuForModule(), CamouflageUpdate(), CheckPowerGridForModule() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, StrongholdPlayerStateManager(), WeatherEventListener(), Load(), WeatherService(), ZonesModule (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, TakeOverCeoRole(), IVolunteerCEOService, AddVolunteer(), ClearVolunteer(), GetExpiredVolunteers(), GetVolunteer() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), GetAll(), Insert(), Perpetuum.Zones.ZoneEntityRepositories, Update(), if() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, AggregateFieldExtensions(), switch(), Perpetuum, IsPublic(), if(), GetFormula() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), Perpetuum.Zones.Effects, SetupEffect(), OnRemoved(), CorporationEffect, if() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, CheckNonConcreteAndThrow(), PutPlantOrThrow(), IsPositionValidForPlantingOrThrow(), IsWallAmountMatch(), PlaceConcreteOrThrow(), IsWallConditionsMatch(), if() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, if(), BinaryStream(), ReadBytes(), for(), AppendInt(), AppendByte(), AppendGuid() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), CanApplyEffect(), if(), RemoteSensorBoosterModule(), Perpetuum.Modules.EffectModules (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, DequeueTerraformingOperations(), AffectedTile(), TerraformHandler(), if(), EnqueueTerraformingOperation(), SendAffectedPositions(), ProcessAffectedPositions() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), Start(), Perpetuum.Zones.Beams, Dispose(), BeamBuilder(), BeamExpiredCallback() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), Perpetuum, Delete(), IReadOnlyRepository, Insert(), GetAll() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), MarketModifyOrder(), BackgroundProcess(), catch(), foreach(), if() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems(), using(), Perpetuum.RequestHandlers, CheckContainerType() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawBlockingByDefinition(), BlockingInfo(), CleanBlockingByDefinition(), CleanEnvironmentByUnit(), DrawEnvironmentByUnit(), DrawEnvironmentForDecor(), ZoneExtensions (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), ProductionLine(), CreateFromRecord(), if(), LoadByProductionId(), IsActive(), GetDecalibratedEfficiencies() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, foreach(), if(), Position(), Point(), GetNeighbours(), SqrDistance(), ToPosition() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, Perpetuum.Services.ProductionEngine.Facilities, GetInsuranceDays(), InsuranceQuery(), GetFeeExtensionBonus(), GetSlotExtensionBonus(), GetTimeExtensionBonus(), RealMaxSlotsPerCharacter() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetSpreadingBasedWinnerPlantType(), GetPlantRule(), foreach(), GetPlantInfoForClient(), for(), if() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, HandleRequest(), Perpetuum.RequestHandlers, LoadAll(), if(), ToDictionary() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, FindSpawnPosition(), CheckMessage(), CheckState(), ExpireWave(), CheckReinforcements(), GetNextWave(), OnSpawning() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Factory(), catch(), while(), Flush(), FileLogger(), if() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName, HandleRequest(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), Receive(), Disconnect(), if(), OnHandleSocketException(), OnReceived(), OnProcessReceivedRawData() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), CreateNew(), OnPropertyChanged(), OnIsQueuedChanged(), Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, MarketCleanUpService(), Perpetuum.Services.MarketEngine, using(), if(), Update(), catch() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, catch(), ActivityTypeOption(), BuildMaterialLists(), IsCategoryMatch(), OnPropertyChanged(), ObjectiveFilterOption(), ScoringModeOption() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToString(), ZoneConfigurationReader(), Perpetuum.Zones, GetAll(), IZoneConfigurationReader, GetStorage() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): Item.cs, Unstack(), foreach(), StackTo(), GetBasePropertyModifier(), if(), CheckOwnerOnlyCharacterAndThrowIfFailed(), UpdateAllProperties() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, EntityDefaultRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Perpetuum.Zones.PBS.DockingBases, IsDeconstructAllowed(), OnUpdate(), JoinChannel(), Kill(), OnEnterZone(), SetDeconstructionRight() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnFirstLoaded(), OnAddThresholdClick(), EquipmentSetsView(), InitializeComponent(), if(), OnAddMemberClick() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), DeleteArtifactsByMissionGuid(), DeleteArtifact(), ArtifactRepository() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Perpetuum.AdminTool.Translations, Load(), InvalidOperationException(), Save(), UnusedLanguages(), TryAddKey(), TryAddLanguage() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetPrototypePair(), GetOriginalDefinitionFromPrototype(), GetProductionDuration(), GetItemReserchLevelByCalibrationProgram(), GetProductionPriceModifier(), Perpetuum.Services.ProductionEngine, IsPrototypeDefinition() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonLeaderboardReward, SeasonCharacterPoints, SeasonObjective, SeasonPackageItem, SeasonTier, Season (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), OnSpawned(), OnFlockAdded(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnFlockAllMembersDead(), RemoveFlock(), OnUpdate() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, WriteLog(), PaybackHalfCollateral(), PaybackReward(), ReturnToLocalPublicContainer(), TransportAssignment(), PaybackCollateral(), if() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), CreateTransaction(), DbQueryFactory(), CreateTransactionAsync(), Query(), Perpetuum.Data (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), GenerateFakeInfoForArtifact(), if(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoForFetch(), GenerateFakeInfoWithSearchOriginAndRandom(), foreach() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, SetGang(), Perpetuum.Zones, RemoveUnit(), GetPlayer(), Enter() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, ForceDeconstruct(), if(), OnConstructionLevelChanged(), SetToDeconstruct(), SendAttackAlert(), OnOnlineStatusChanged(), SetOnlineStatus() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), ZoneCreateTerraformLimit, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), Clear() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, foreach(), ExtensionPickItem(), AddRow(), Initialize(), LoadFromClone(), Perpetuum.AdminTool.NewRobot (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), RemoveAggModRow(), Initialize(), LoadFromClone(), AddModPropertyRow(), AddAggModRow() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.20
Nodes (10): Layer.cs, GetArea(), CopyFromStreamToArea(), fixed(), CopyAreaToByteArray(), if(), Perpetuum.Zones.Terrains, SetArea() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), HandleRequest(), GetFittingPresetRepository(), CorporationFittingPresetRepository(), if(), Perpetuum.RequestHandlers.FittingPreset (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Insert(), Perpetuum.Items.Templates, Update(), Get(), Delete() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, GetSpecificMappingAsync(), catch(), GetAllMappingsAsync(), GetExternalIPAsync(), RegisterMapping(), ToString(), PmpNatDevice() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AreaBomb, AcceptVisitor(), if(), Initialize(), OnSummonSuccess(), Perpetuum.Zones.Eggs (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnAction(), OnError(), AddProperty(), foreach(), ModifyValueByReactorRadiation(), GetDamageBuilder(), Perpetuum.Modules (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest, Perpetuum.RequestHandlers.Socials, if(), PerpetuumException(), using(), switch() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), CalculateTime(), Perpetuum.Zones.Scanning.Scanners, GetRandomModifier(), if(), foreach() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), SubtractFromWallet(), TransferCredit(), Perpetuum.Accounting.Characters, GetWallet(), CharacterWalletHelper() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, Perpetuum.Modules.EffectModules, if(), AddProperty(), ShieldGeneratorModule(), switch(), SetupEffect() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, UnequipAmmoToContainer(), ConsumeAmmo(), InitAmmo(), GetAmmo(), ClearChildren(), Perpetuum.Modules, CheckLoadableAmmo() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, AddConfigRow(), if(), Initialize(), HasDuplicateConfigColumns(), foreach(), RemoveConfigRow() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, CommandText(), ExecuteNonQuery(), Perpetuum.Data, ExecuteSingleRow(), DbConnectionFactory(), Timeout(), using() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, GetCharacterFromEncryptedTicket(), CreateAndEncryptFor(), Encrypt(), Perpetuum.Zones, TryDecrypt(), using() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), TimeoutException(), if(), Perpetuum.Threading, Read(), ReadLock() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, CreateFromProgressUpdate(), SetCurrentTargetOrder(), Init(), foreach(), GetRunningMissionsSql(), Perpetuum.Services.MissionEngine.Missions, LoadZoneTargets() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): Entity.cs, Entity(), BaseInfoToDictionary(), OnSaveToDb(), OnEnlistTransaction(), OnCompletedTransaction(), OnRollbackTransaction(), if() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Stop(), Start(), StopAndDispose(), ProcessQueue(), EnqueueMove(), Create(), Perpetuum.Players (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Perpetuum.Services.EventServices, AttachListener(), foreach(), OnMessageReceived(), Log(), Update(), Start() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, using(), Save(), IsHostileFor(), OnBeforeRemovedFromZone(), Perpetuum.Zones.RemoteControl, OnUpdate(), foreach() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ToDictionary(), RelayInfo, Factory(), Build(), if(), Perpetuum.Services.Relay (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, EnergyStateFactory(), ActiveCoreState(), if(), PBSTurret(), IsHostileCorporation(), IsHostile(), WarmUpCoreState() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), TradeAccept(), Perpetuum.RequestHandlers.Trades, catch(), HandleRequest(), if() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): Flock.cs, Log(), CreateMemberInZone(), AddMember(), if(), Flock(), RemoveMember(), OnNpcCreated() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, catch(), Perpetuum.AdminTool.Views, OnCommitClick(), MainWindow(), OnOpenSettingsClick(), InitializeComponent() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), Get(), GetAll(), GetAllByDockingBase(), Delete(), GetAllByCharacter(), Update() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, Perpetuum.Zones.PBS.EnergyWell, OnInsertToDb(), GetDebugInfo(), OnUpdateToDb(), PBSActiveObjectAction(), OnLoadFromDb(), ToDictionary() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, Perpetuum.Accounting, PerpetuumException(), OnCommited(), SetBalance(), OnBalanceUpdating(), AccountWallet() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, in(), CreateTeleportDescriptionFromRecord(), if(), GetAll(), TeleportDescriptionRepository(), UpdateActive() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, action(), Perpetuum, Profiler, ExecutionTimeOf(), if(), for() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, MissionBonusCollector, ActiveBonuses(), foreach(), GetBonusWithConditions(), AddBonus(), ToDictionary() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick(), InitializeComponent(), EntitiesView(), OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), LoadAllAsync(), ToIntArray(), RobotTemplateEditorRepository(), ToInt(), Perpetuum.AdminTool.Templates (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, DoGetRelicListDictionary(), AddRelicToZone(), while(), RefreshBeam(), using(), SpawnRelic(), if() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToString(), Traverse(), while(), Perpetuum.Services.TechTree, CreateFromDataRecord(), Extension(), GetEnablerExtension() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Crypt(), Rc4(), Encrypt(), lock(), Decrypt(), for() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, if(), ResetFinishedMissionsOnServer(), GetFinishedAndLastMissions(), AddToFinishedMissions(), FinishedMissionsClearCache() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, GetRobot(), GetOrLoadRobotForCharacter(), LoadRobot(), RobotHelper(), Perpetuum.Robots, LoadRobotOrThrow() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), IsSet(), Perpetuum.AdminTool.Entities, Describe(), foreach(), Bit() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, BuildPath(), while(), ProcessHostiles(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), UpdateHostiles(), SetLockForHostile() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, QuadTreeNode(), Remove(), Perpetuum.Collections.Spatial, TryAdd(), GetNodes(), for() (+2 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, if(), CreatePortMapAsync(), DeletePortMapAsync(), CreatePortMapListen(), while(), NotSupportedException(), InternalCreatePortMapAsync() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, ipExtractor(), Open.Nat.Utils, UnicastAddresses(), IPAddresses(), DnsAddresses(), GatewayAddresses() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, AuthenticateAsync(), AuthOutcome, Authenticator(), if(), catch() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), EnsureLock(), RunSupportModules(), UpdateMovement(), SupportAI(), while(), if() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSMakeConnection, using(), catch() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, IRelicLoot, HasValidLoots(), RelicLootReader, Perpetuum.Services.Relics, GenerateLoot(), CreateRelicLootFromRecord(), foreach() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), OnUpdate(), IsInRangeOf3D(), OnUnitsFound(), AcceptVisitor(), GetNoticedUnits(), LandMine (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Start(), Stop(), Update(), RefreshQueue(), foreach(), Perpetuum.Services.Relay, EnqueueAccount() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, foreach(), DeleteAll(), GetCorporationApplications(), ToDictionary(), GetApplicationsByCharacter(), Perpetuum.Groups.Corporations.Applications (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, Equals(), SetFlags(), return(), HasFlags(), Perpetuum.Zones.Terrains (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, if(), ZoneSmooth, Perpetuum.RequestHandlers.Zone, return(), foreach(), CalculateBufferOffset() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), ArtifactInfo(), DynamicArtifactInfo(), Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), if() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), ContainerMover, foreach(), ContainerFinder() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, CanRefreshNow(), AutoMarketViewModel(), Perpetuum.AdminTool.ViewModels, OnIsRefreshingChanged(), LoadAsync(), RefreshNow() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, Perpetuum.Zones.Effects, GetEffectInfosDictionary(), GetEffectDefaultModifiersDictionary(), GetEffectDefaultModifiers(), EffectHelper(), foreach() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), SetActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence(), DeactivatePresence(), SapAttackerPresence() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, SaveParticipantsToDb(), Perpetuum.Zones.CombatLogs, CreateReportData(), foreach(), Save(), if() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Perpetuum, ReverseTensionedEaseInEaseOut(), DistanceFromLineSegment(), Vector2(), TensionedEaseInEaseOut(), DistanceFalloff(), DirectionToVector() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), OnLoaded(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnReloadClick() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), DirectMessenger(), Perpetuum.Services.EventServices, NpcChatEcho(), if(), HandleMessage() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, MineralScanResultItem(), if(), Create(), ToDictionary(), ToScanResult(), Perpetuum.Zones.Scanning.Results (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, BuildScanOneTileResultPacket(), foreach(), OnMineralScanned(), using(), Perpetuum.Zones.Scanning.Scanners, Visit() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Stop(), GetTimeRemained(), Start(), SetEvent(), Perpetuum.Services.EventServices, GetBonus(), EndEvent() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, IntrusionSiteInfo(), if(), Get(), SetOwner(), ToDictionary(), SaveToDb() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), SpawnAllMembers(), GetFlockOrThrow(), GetFlock(), GetMembers(), MembersCount() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, MarketAutoOrdersManager, ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine, RecalculatePricesAndRenewOrdersAsync(), Update(), Stop() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, IStandingController, AddStandingInfoToDictonary(), IHaveStandingLimit, if() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnEnterZone(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), GetTargetUnits(), ApplyEffect(), foreach() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Perpetuum.Services.Channels, Ban(), IsBanned(), IChannelBanRepository, GetBannedCharacters(), UnBanAll() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Equals(), EffectToken(), Perpetuum.Zones.Effects, ToString(), if(), NewToken() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), UpdateMemberRole(), Perpetuum.Groups.Gangs, IGangRepository, GetGangIDByMember(), DeleteMember() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), GetLogEventRecords(), CreateLogEventFromRecord(), Perpetuum.Services.TechTree, GetAll(), if() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, GetTrade(), if(), lock(), Perpetuum.Services.Trading, TradeService, AddTrade() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), Perpetuum.Services.Channels, UnBanAll(), UnBan(), GetBannedCharacters(), ChannelBanRepository (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), foreach(), GetAllMajorExtensions(), GetAllCorporationExtensions(), GetAllSparkExtensions(), GetAllSchoolExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), GetRelicListDictionary(), IRelicManager, Start(), Stop(), Update() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, RemoveSelectedStat(), Discard(), OnRowChanged(), AddStat(), Perpetuum.AdminTool.ViewModels, EntityDetailViewModel(), EnqueueDelete() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, EntityDynamicProperties, Clear(), Contains(), Remove(), return(), Set(), ToGenxyString() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, Perpetuum.Modules.EffectModules, UpdateAllProperties(), if(), CreateEffect(), GetProperties(), EccmModule() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, CreateLoots(), ArtifactScanner(), if(), SpawnNpcs(), Scan(), Perpetuum.Zones.Artifacts.Scanners (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, Perpetuum.Bootstrapper.Modules, switch(), Load(), foreach(), if() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, HandleCombatEvent(), Factory(), CombatSummary(), switch(), ToDictionary(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, ToDictionary(), AcceptVisitor(), GetDebugInfo(), if(), PBSActiveObjectAction() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), CreateItemRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers, if(), GetTargetContainer() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), foreach(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels, catch(), OnIsLoadingChanged() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, RemoveFriend(), GetFriends(), GetFriendSocialState(), ICharacterSocial, Perpetuum.Services.Social, ToDictionary() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, CreateNew(), if(), Perpetuum.AdminTool.Seasons, RefreshOriginalFromCurrent(), SeasonRow() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnAfterPropertyChanging(), OnPropertyChanged(), OnPropertyChanging(), NullProperty(), SetValue(), CalculateValue() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Update(), IsPassed(), Reset(), Perpetuum.Timers, if(), IntervalTimer() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneDamage(), AcceptVisitor(), ModifyDroneArmorMax(), Initialize(), Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount(), ModifyDroneHarvestingAmount() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), catch(), foreach(), EconomyMoneySupplyViewModel(), CanRefresh(), RefreshAsync() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), GetOrThrow(), PublicContainer, Perpetuum.Containers, CreateWithRandomEID(), if() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, LookupCache, RefreshTemplatesAsync(), while(), RefreshEntitiesAsync(), RefreshAllAsync(), Perpetuum.AdminTool.Common (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, if(), RunAction(), GenerateNewNode(), WriteLog(), TryGetNode(), GetNodesByArea(), AddNode() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, GetQueueInfoDictionary(), EnqueuePlayer(), LoadPlayerAndSendReply(), SendReplyCommand(), RemovePlayer(), Perpetuum.Zones (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitEffectChanged(), OnUnitVisibilityUpdated(), Perpetuum.Zones.NpcSystem, UpdateUnitVisibility(), UpdatePlayerVisibility(), SelectOptimalLockTargetFor(), switch() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), SetBalance(), OnCommited(), OnBalanceUpdating(), CharacterWallet(), GetBalance() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, CreateItemShopEntryFromRecord(), Buy(), foreach(), Perpetuum.Services.ItemShop, ItemShopEntry(), GetEntry(), IsInOperationRange() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, LoadAllianceInfo(), SelectOpposingAlliance(), if(), GetAllDefaultCorporationEid(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), GetAllianceEidByPostFix() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, CreateFromDbDataRecord(), Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), if(), RareMaterialHandler(), RareMaterialInfo() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners, if(), BuildPacket(), foreach() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), if(), foreach(), PerpetuumException(), Create(), Perpetuum (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, IdleAI(), Enter(), ToAggressorAI(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, SetDespawnTime(), OnEnterZone(), ApplyEffect(), GetTargetUnits(), foreach(), CheckDeploymentAndThrow(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), CreateSuccessBeam(), SimpleSwitch, Perpetuum.Services.MissionEngine.MissionStructures, if(), CanUseAndCheckError() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Perpetuum.Accounting.Characters, Get(), NotImplementedException(), GetAllByAccount(), CachedCharacterProfileRepository(), GetAll() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), switch(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketAddCategory(), foreach() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSResearchLabEnablerNode, PBSReprocessEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSPrototyperEnablerNode (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, Perpetuum.AdminTool.Editing, BuildDelete(), foreach(), if(), BuildInsert(), ComputeBulkChanges() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), foreach(), LoadAsync(), catch(), if(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetResearchLevelByDefinition(), ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), IsMatchingWithItem(), GetResearchLevel() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, WriteLog(), PruneInactiveHostiles(), UpdateMovement(), foreach(), CoveringAI(), if(), while() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, GoodiePackHandler(), foreach(), CreateFromRecord(), for(), Redeem(), RedeemableItemInfo(), RedeemDone() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, RobotTemplateRelations(), GetAll(), CreateRobotTemplateRelationFromRecord(), Get(), foreach(), Perpetuum.Items.Templates (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, DoTerraform(), ProcessAreaHelper(), AcceptVisitor(), Prepare(), FillBufferWithCurrentAltitude(), if(), VisitTerraformingOperation() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), ModuleInfo(), Perpetuum.Robots.Fitting, ToGenxyString(), if() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, OnIsInDetailChanged(), if(), foreach(), BackToList() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), ClearPlantsCircle(), ClearConcreteCircle(), CreateGarden(), Perpetuum.Zones.Terrains, SetConcreteCircle(), foreach() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, if(), GetOrAddStandingHolder(), foreach(), StandingHandler(), SetStanding(), StandingsHolder(), SendStandingDataChangedToHosts() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, switch(), UpdateProperty(), Perpetuum.Modules.Weapons, CheckAccuracy(), AcceptVisitor(), CalculateValue(), ApplyEffectModifiers() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Factory(), AddMember(), foreach(), Perpetuum.Services.ProductionEngine, GetQueryDictionary(), WriteSessionToSql() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): Lock.cs, Update(), switch(), Start(), LockEventHandler(), Cancel(), AcceptVisitor(), Lock() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, OnNext(), IEventProcessor, NotImplementedException(), HandleMessage(), OnError() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, IsExistingIndex(), AcceptVisitor(), CheckConsistency(), CoinQuantity(), foreach() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), ItemEnablerExtensionChecker(), Check(), CheckItemEnablerExtensions(), if(), CheckExtensions() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, if(), BuildInsert(), ComputeBulkChanges(), BuildDelete(), foreach(), RawSqlChange() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnDoubleClick(), Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick(), CategoryFlagsPickerWindow(), InitializeComponent() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateInteractionBeam(), AcceptVisitor(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), if() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), Insert(), ChannelRepository(), GetAll(), Delete(), Channel() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmap(), CreatePassableBitmap(), if(), CreateBitmap(), Bitmap(), Perpetuum.Zones (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Perpetuum.Players, PlayerDeathLogger(), Write(), NpcDeathLogEvent, WriteLogEventToDb(), GetHistory() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, RefreshAll(), WarmUpEnergyState(), PBSHighwayNode(), foreach(), EnergyStateFactory(), ActiveEnergyState(), Enter() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, LoggersModule, if(), ChannelLogger(), Load(), LoggerCache(), return() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, ToString(), Perpetuum.GenXY, IsEmpty(), ToDictionary(), GetHashCode(), string(), FromDictionary() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, TransportAssignment(), PrepareDeliverOneAssignment(), using(), SendCommandWithTransportAssignmentsAndContainer(), foreach(), AdministerDelivery(), catch() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, IsActivePresence(), DeactivatePresence(), NpcReinforcementWave() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, PowerGridProperty(), CpuProperty(), CalculateValue(), foreach(), DecayChanceProperty(), if(), SimulateFitting() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnPropertyChanged(), OnActivityTypeChanged(), OnPointsPerUnitChanged(), GetEffectiveRateLabel(), if(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), if(), BuildDelete(), ComputeBulkChanges(), foreach(), BuildInsert() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), WithError(), SetupMessageSender(), if(), SetData(), SetCommand(), MessageBuilder() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), VisitMobileStrongholdTeleport(), HandleRequest(), GetTeleportDescription(), using(), GetTeleport(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildDelete(), BuildInsert() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): Gate.cs, OpenOrClose(), DeleteAndCleanUp(), if(), HasAccess(), Gate(), for(), using() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned, using(), catch() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction(), OnRepair(), if(), OnError() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, IsSkipped(), Perpetuum.Services.ProductionEngine, ProductionComponent(), ProductionLiveComponent, EffectiveAmount(), ToDictionary() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel(), IsCollectorAvailable(), CheckTutorialMissions(), IsConfigMissionAvailable(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, DeleteRegisteredMembers(), ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, foreach() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), catch(), Stop(), Update(), if(), Perpetuum.Threading.Process (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditChange(), SetInvolvedCharacter(), TransactionLogEventBuilder, SetCharacter(), SetTransactionType(), SetCreditBalance(), Build() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), Perpetuum.Zones.Effects, EffectTargetSelector(), foreach(), OnRemoved(), GetTargets(), AuraEffect (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): Mission.cs, LoadIssuer(), GenerateMissionFromRecord(), GetSlimInfo(), InitIssuer(), ArgumentOutOfRangeException(), if(), switch() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), RawSqlChange(), Perpetuum.AdminTool.NewItem, foreach(), Build(), AppendEntityInsert() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), Perpetuum.AdminTool.NewItem, LoadFromClone(), AddRow(), Initialize(), foreach() (+1 more)

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), ProductionCost, Perpetuum.Services.ProductionEngine

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), foreach(), GenerateNoise()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, foreach(), OnAddClick(), InitializeComponent(), OnCancelClick(), AddPresenceRowWindow(), Perpetuum.AdminTool.Views

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), OnAddClick(), InitializeComponent(), if(), Perpetuum.AdminTool.Views

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), GetRandomTargetPosition(), if(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), Perpetuum.Groups.Corporations, Insert(), CreateVolunteerCEOFromRecord(), Delete(), Get(), NotImplementedException()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): Robot.cs, GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), StopAllModules(), if(), InitComponents(), ResetTimer()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, DamageTakenEventArgs, CombatEventArgs, DemobilizerEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), CheckArguments(), Command(), foreach(), ToString(), Perpetuum

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), return(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList(), Perpetuum.AdminTool.Packages

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithDuration(), Build(), foreach(), EffectBuilder(), if(), WithPropertyModifier(), WithOwner()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), EffectFactory(), EffectEventHandler(), ApplyTo(), AppendToStream(), OnTick(), Perpetuum.Zones.Effects

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, foreach(), Get(), Insert(), LoadAllConfig(), Update(), PerpetuumException()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), AddProperty(), EnergyDispersionEventArgs(), EnergyDispersionModule(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Reset(), Perpetuum.Timers, TimeKeeper(), Update(), Start()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, Perpetuum.Zones.NpcSystem, GetActivePresence(), HasActivePresence(), GetAllActivePresences(), GetNextPresence()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, if(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), foreach(), SignalParticipationAsync(), MissionHandler()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), Start(), Perpetuum.Accounting, Stop(), foreach(), Update(), using()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers, using(), MineralScanResultMove

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, using(), PerpetuumException(), ItemShopBuy, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Start(), RandomMovement(), Perpetuum.Zones.Movements, if(), SelectRandomDirection()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, CalculateValue(), foreach(), if(), UnitProperty(), IsRelated(), Perpetuum.Units

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Perpetuum.Robots.EquipmentSets, if(), foreach(), ApplySetEffect(), SetBonusEffectApplicator, Update()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), Compute(), foreach(), Perpetuum.Robots.EquipmentSets

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), MatchesFilter(), if(), foreach(), AddSetThresholdViewModel(), Perpetuum.AdminTool.ViewModels

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, FlushCache(), GetAnyInfoDictionary(), Get(), LoadCorporateInfo(), Perpetuum.Groups.Corporations, ToDictionary(), RemoveFromCache()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, CreateCharacterProfileFromRecord(), GetAll(), CharacterProfileRepository, Get(), Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, Format(), GetHistory(), Log(), LogEventFormatter()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, switch(), SetRenewRequired(), Perpetuum.Modules.AdaptiveAlloy, SetupEffect(), RegisterDamage(), while(), Unequip()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, ToDictionary(), while(), Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), if(), IsBlocking(), PlantPhase

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, if(), AddSafeSpawnPoint(), HandleRequest(), SendSafeSpawnPoints(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, while(), SignInInfo(), LoginQueueService(), lock(), if(), DequeueAccountInfo(), SendQueueInfoToWaitingClients()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, PerpetuumException(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), using(), SparkTeleportSet()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), foreach()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, Perpetuum.RequestHandlers.RobotTemplates, if(), HandleRequest(), using(), RobotTemplateAdd(), SendRobotTemplateListWhenTransactionCompleted()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Start(), Perpetuum.Services.Sessions, SessionCountWriter(), Stop()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, HandleRequest(), FittingPresetApply(), foreach(), using(), Perpetuum.RequestHandlers.FittingPreset, if()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, BlockingInfo(), Equals(), HasFlags(), return()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, Perpetuum.Services.Channels, ChannelMember(), HasRole(), ToString(), ToDictionary(), WithRole()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), if(), GetLineOfSight(), ExpiringLosHolder(), UnitVisibility(), Perpetuum.Units

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), ActiveHackingSAP(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), OnModuleUse()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, return(), IsRobotAllowed(), ChangeModule(), if(), EquipModule(), foreach(), InitModules()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, Perpetuum.RequestHandlers.Gangs, GangSetLeader(), HandleRequest(), if(), using(), PerpetuumException()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), SimpleTileTerraformingOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), ProduceDirection()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangKick(), if(), using(), PerpetuumException()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, CharacterExtensions(), Perpetuum.Services.ExtensionService, Clear(), Get(), if(), Remove()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToPacket()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, HasArtifacts(), foreach(), GetNextArtifactType(), FindArtifactPosition(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, while()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangLeave(), if(), PerpetuumException()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), DoTeleportAsync(), catch(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), if()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), if()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactInfo(), GetArtifacts(), GetArtifactLoots(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), TechTreeDonate(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 651 - "Entity (Community 651)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), LootItem(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory(), Format(), LogMessage()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, Perpetuum.AdminTool.Export, PartRef(), ExportAsync(), ParsePartIds(), while(), var(), return()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), using(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), foreach(), Perpetuum.Zones.Scanning.Scanners

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Save(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, Load(), TryAddKey(), TryAddLanguage(), TranslationsViewModel()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, OpenSettings(), LoginAsync(), Cancel(), LoginViewModel(), Perpetuum.AdminTool.ViewModels, switch()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, AddAmount(), Perpetuum.Common, ICentralBank, CentralBank, Update(), SubAmount()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, if(), AcceptVisitor(), AddProperty(), TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, if(), GetAll(), CreateUnit(), catch(), Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateNpcBossAddSpawn(), CreateFromRecord(), CreateOreNPCSpawn(), NpcReinforcementsRepository

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangSetRole()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), if(), InitializeComponent(), AddSetThresholdWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadPlantRulesWithOverrides(), if(), foreach(), LoadRuleByName()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), foreach(), DisplayException(), catch(), Perpetuum.Server, if()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), TryDequeue(), PriorityQueue(), Enqueue(), Perpetuum.Collections, if()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, if(), HandleRequest(), GangDelete(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), OnEnterZone(), AddLock(), AcceptVisitor(), OnUpdate(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), for(), if()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, OnTargetScanned(), BuildScanResultPacket(), foreach(), if(), UnitScannerModule, ScanItems(), Perpetuum.Zones.Scanning.Modules

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, GetAll(), Get(), NotImplementedException(), CachedReadOnlyRepository()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, if(), Add(), GetByAccount(), GetByCharacter(), Stop(), SessionManager(), OnSessionAdded()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), ReturnCorporationOwnderItems(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Send(), Perpetuum.Network, ITcpConnection, Disconnect(), Receive()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithExplosionRadius(), if(), WithDamage(), WithAttacker(), WithFalloff()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), OnAddClick(), OnSaveClick(), while(), RobotTemplateRelationsView()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, TradeBegin(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), if()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), foreach(), HandleRequest(), ExtensionRevert, if(), Perpetuum.RequestHandlers.Extensions

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, MoveToTrash(), IsItemTrashed(), Get(), return(), Perpetuum.Containers.SystemContainers

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), if(), Close(), SeasonWizardWindow(), Perpetuum.AdminTool.Views, OnFinishOrNextClick()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Perpetuum.Network, Start(), if(), AcceptSocketCallback(), catch(), ListenerHelper()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, MineralScanResultDelete

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetDestinationZones(), foreach(), GetAll(), IMobileTeleportToZoneMap

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, LoadItemAndResearchKit(), EndResearch(), if(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), PerpetuumException(), return()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetMaterialExtensionBonus(), GetAdditiveComponent(), foreach(), GetFacilityInfo(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, ILayer, GetArea(), GetValue(), SetValue(), Perpetuum.Zones.Terrains, SetArea()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, return(), SetValue(), CalculateSlope(), OnAltitudeAreaUpdated(), OnAltitudeUpdated(), Perpetuum.Zones.Terrains, if()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRichestTile(), TargetPoorestTile(), IndustrialTargetSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), TargetRandomTile()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, Perpetuum.Modules, RemoteControlledDrillerModule(), if(), DoExtractMinerals(), AcceptVisitor(), OnAction()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, GetHomogeneousPosition(), DecorDescription, GetServerPosition(), FindQuaternionRotationAndMirror(), FindQuaternionRotation(), ToDictionary()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), Mix(), if(), IsApproximatelyEqual(), IsInRange(), Clamp(), IsZero()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), Load(), foreach(), EntitiesModule, InitItems(), Perpetuum.Bootstrapper.Modules

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddFlockRowWindow(), foreach(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), if(), InitializeComponent(), AddLanguageWindow(), OnCancelClick()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), AddInfoToDictionary(), Perpetuum.Services.ItemShop, CreateTMCoin(), CreateASICoin(), if(), RemoveFromContainer()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), if(), AddAutoMarketItemWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), AddItem(), AutoMarketTradeListViewModel(), catch(), LoadAsync(), Perpetuum.AdminTool.ViewModels, Remove()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, SetOutpost(), PopRelic(), Perpetuum.Services.Relics, BuildAndAddToZone(), if()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogger(), Factory(), GetHistory(), SetMemberRole(), WriteLogEventToDb()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, if(), GameTimeInfo(), FromCurrentTime(), FromTime(), GetDayState()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseGrowthState(), GrowthState(), if(), for(), GrowSpawnState(), NPCBaseSpawnState(), OnSpawned()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), GangEffect, GetTargets(), Perpetuum.Zones.Effects, OnTick(), OnRemoved()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), while(), if(), FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceLoad, LoadZoneSpawnPicksAsync(), LoadAllAsync(), Perpetuum.AdminTool.Npc, while(), PresenceRepository()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitUnitLock(), VisitTerrainLock(), VisitLock()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), IChannelRepository, Delete(), GetAll(), Insert()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), MineDetectorModule(), AddProperty(), if(), SetupEffect()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, SetValue(), Rollback(), Prepare(), GetValue(), Perpetuum.Data, Commit()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, OnCommited(), OnBalanceUpdating(), CorporationWallet(), GetBalance(), SetBalance()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), NpcSafeSpawnPointsRepository()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), Delete(), Add(), ISafeSpawnPointsRepository

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, ClearLog(), ContainerLogEntry, and(), in(), LogsToDictionary(), SaveToDb()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, while(), using(), StartAsync(), AdminMissionStartByRequest(), MissionStartForRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartMission()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), Update(), Start(), Stop()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), GetUnlockedNodes(), AddInfoToDictionary(), GetInfo(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RelocateItem(), AcceptVisitor(), Perpetuum.Robots, AddItem(), ReloadItems(), SendUpdateToOwnerAsync(), RobotInventory

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), OnUpdate(), IncrementPlayerScore(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), Perpetuum.Zones.Intrusion

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, if(), DiscordPinStateRepository, Perpetuum.Services.EventServices, public(), Upsert(), return()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, Perpetuum.AdminTool.Templates, CreateNew(), ApplySnapshot(), RobotTemplateRelationRow(), RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), AttributeFlagsPickerViewModel(), ComposeValue(), BitItem(), if()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), Perpetuum.AdminTool.Economy, EconomyInsuranceRepository(), LoadPricesAsync(), LoadConfigAsync(), RecalculateAsync()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CreateCorporationHangarStorage(), using(), PerpetuumException()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationRentHangar(), HandleRequest(), if(), PerpetuumException()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), ToDictionary(), ExtensionBonus(), Equals(), if(), Perpetuum.Services.ExtensionService

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), AcceptVisitor(), GetByName(), if(), Perpetuum.Containers.SystemContainers

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Visit(), Update()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), Undock, PerpetuumException(), Perpetuum.RequestHandlers

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), TimerAction(), if(), CreateWithRandom(), _action(), Perpetuum.Timers

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, CalculateValue(), IsRelated(), if(), switch(), SpeedMaxProperty()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), VisitGravelLayer(), if(), Execute(), GenerateMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), ZoneDrawRamp, RampSample, PerpetuumException(), MixValues(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Load(), foreach(), GetCommands(), CommandsModule, Perpetuum.Bootstrapper.Modules

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), SupportRemoteControllerModule(), SetupEffect(), Perpetuum.Modules

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), MissionForceAbort(), if(), CleanUp(), CharacterCleaner(), Perpetuum.Accounting.Characters

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), catch(), AddVolunteer(), ClearVolunteer(), TakeOverCeoRole(), using(), Perpetuum.Groups.Corporations

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), ToString(), if(), AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), GetMaximalQuantity(), Perpetuum.Containers

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), LoadFromClone(), OnDefinitionNameChanged(), OnCategoryFlagsChanged(), SuggestDescriptionToken()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetExtensions(), Perpetuum.Services.ExtensionService, IExtensionReader, GetRobotComponentExtensionBonus()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if(), AddProperty(), IndustrialRemoteControllerModule()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, TimeTracker(), Extend(), Reset(), Perpetuum.Timers, Update(), ToString()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), IMineralNodeRepository, Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, Delete(), GetAll()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), ToCharacters(), SendPacket()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, while(), SendReplyCommand(), ZoneEnterQueueService(), OnQueueChanged(), lock(), if(), LoadPlayerAndSendReply()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), ToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, ToString(), OnMemberDead(), GetNextSpawnTime(), GetRespawnTime()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, ConvertBack(), if()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): Mapping.cs, switch(), ToString(), Open.Nat, Equals(), IsExpired(), GetHashCode(), ShoundRenew()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayQuantityAndReward(), PayReward(), PayAsArtifact(), MissionTargetRewardCalculator(), Log(), if(), PayAsMineral()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, MissionSwitch(), CanUseAndCheckError(), GetUseResult(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, Use()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Update(), Perpetuum.Threading.Process, Create(), AnonymousProcess(), Stop(), Start()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), IRoamingPresence, Log(), Perpetuum.Zones.NpcSystem.Presences, RoamingPresence(), OnUpdate()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), DeleteAndInform(), if(), DeleteInsurance(), return(), SendInsuranceListToCharacter(), IsInsured()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetComponentsFromRunningTargets(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToString(), SetTargetDefinition(), ToDictionary()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), while(), SetLock(), CombatDroneAI(), BuildPath(), if(), SetPrimaryUpdateDelay()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, Perpetuum.Modules, RemoteControlledHarvesterModule(), if(), AcceptVisitor(), DoHarvesting(), OnAction()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), foreach(), if(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), UpdatePositionById(), MissionLocation(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), if(), PerpetuumException()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, CreateSuccessBeam(), catch(), CreateInteractionBeam(), AcceptVisitor(), using(), Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, Init(), for(), if(), foreach(), ProcessStuff(), ProcessEnquedAreas(), PBSHighwayHandler()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), return()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, LotteryItem(), if(), AcceptVisitor(), PickRandomItem(), WeightInfo(), Perpetuum.Items

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), if(), Create(), AcceptVisitor(), Perpetuum.Containers, InfiniteBoxContainer

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, if(), GetAll(), Get(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), OnPresenceExpired(), Factory(), LoadAll(), GetPresences(), _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Perpetuum.Services.Sparks, DeleteRelatedExtensions(), foreach(), Spark, ToDictionary(), SetRelatedExtensions()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, RefreshAsync(), CanRefresh(), Perpetuum.AdminTool.ViewModels, catch(), EconomyNicFlowViewModel(), var(), TotalIn()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, HandleRequest(), DockAll(), foreach(), catch(), using(), Perpetuum.RequestHandlers

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), FlockSnapshot, Perpetuum.AdminTool.Npc

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), TeleportUse(), if(), switch(), ValidatePlayer(), VisitTeleport(), VisitMobileTeleport()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), if(), OnUpdate(), DoDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), if(), HandleRequest(), foreach(), RedeemableItemRedeem(), Perpetuum.RequestHandlers

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), AddProcess(), Start(), RemoveProcess(), Perpetuum.Threading.Process, while(), UpdateLoop()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), OnCancelClick(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnOkClick()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, NpcsModule, Load(), if(), return(), switch()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZonePutPlant, using(), PerpetuumException()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), GateSetName, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, NpcLootRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), Initialize(), AddResearchCost(), AddEnablerExtension(), AddTechTreeRow(), Perpetuum.AdminTool.NewItem, LoadFromClone()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, BuildHttpWebRequest(), MappingException(), Open.Nat.Upnp, foreach(), catch(), GetXmlDocument(), BuildMessageBody()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, default(), while(), IsNullOrEmpty(), return(), for(), action()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), AddAutoMarketItemViewModel(), foreach(), if(), OnFilterTextChanged()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), if()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), EnqueueKill(), IsHostile(), if(), SetEP(), Npc(), SearchForMissionOwnerAndSubmitKill()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationVolunteerForCeo(), PerpetuumException()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), RemoveFriend(), GetFriends(), foreach(), Perpetuum.Services.Social, GetFriendSocialState(), SetFriendSocialState()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), using(), KioskSubmitItem, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, foreach(), Describe(), Entry(), CategoryFlagsCatalog(), if()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), DeleteTree(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework, ForceUpdate(), foreach()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnSaveClick(), while(), OnReloadClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), NpcLootView()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), Perpetuum.AdminTool.ViewModels, Save(), ConnectionSettingsViewModel(), BuildSnapshot()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), CheckTargetConsistency(), if(), PerpetuumException(), Log(), SetTargetPosition_ConfigTarget(), switch()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, TakeDamage(), CalculateAbsorbedDamage(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, foreach(), CalculateKersValue(), while()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, catch(), CheckTradersAndThrowIfFailed(), HandleRequest(), TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), GetMissionLog(), HandleRequest(), MissionLogList

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), StackItems, using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest(), foreach(), MarketInsertAverageForCF()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, if(), GetTerminalPositionsFromZone(), foreach(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), MissionSpotStat(), MissionSpot()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), OnApplyEffect(), GetTargetUnits(), CollectCoreConsumption(), foreach(), PBSEffectEmitter

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteCast, if(), using()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), SelectPrimaryTarget(), Exit(), Perpetuum.Zones.NpcSystem.AI, Enter(), AttackHostile(), Update()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ILootGenerator, GetInfos(), Generate(), GetGenerators(), ISplittableLootGenerator

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), if(), ActivityEvent(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, RefreshOriginalFromCurrent(), PresenceRow(), Perpetuum.AdminTool.Npc, ApplySnapshot(), CreateNew(), PresenceSnapshot

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, if(), GetAngle(), for(), LineTo(), IsInRange()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, using(), ZoneDecorDelete, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), AcceptVisitor(), GetTrainingCorporation(), TrainingDockingBase(), return(), Perpetuum.Zones.Training

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), catch(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), AutoMarketOrdersViewModel(), OnCategoryFilterChanged(), OnIsLoadingChanged()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, foreach(), if(), AcceptVisitor(), BlurTerraformingOperation(), ProduceDirection()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, CreateMtProductFromRecord(), Get(), GetAll(), MtProductRepository, Perpetuum.Accounting, if()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), Get(), CreateRobotTemplateFromRecord(), Perpetuum.Items.Templates, RobotTemplateReader, if()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, if(), AcceptVisitor(), AddProperty(), TargetBlinderModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), foreach(), DeletePortMapAsync(), CreatePortMapAsync(), catch(), RenewMappings(), RenewMapping()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, Factory(), EnqueueProgressInfo(), DeliveryHelper(), AddKeys(), if()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, Perpetuum.Services.Insurance, ToString(), PayOut(), InsurancePayOut(), InsuranceDescription, if()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, DistanceConstants, foreach(), GetEnumDictionary(), if()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, IZoneUnitRepository, Update(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, if(), HandleRequest(), using(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, DockingBaseHelper(), CreateUnit(), UnitHelper(), return(), if(), GetAllPublicDockingBases()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), switch(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnBackClick(), SeasonDetailView(), while(), InitializeComponent()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), EntityAttributeFlags(), HasFlag(), Perpetuum.ExportedTypes, SetFlag()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate(), HandleRequest(), if()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactLoots(), GetArtifactInfo(), IArtifactReader, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), OnAction(), Perpetuum.Modules, AcceptVisitor(), AddProperty(), ModifyValueByReactorRadiation()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, MissionTargetInProgress(), Advance_SimpleTarget(), AdvanceTarget_WithQuantity(), if(), WriteSuccessLog(), PerpetuumException()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), TriggeredMissionStart(), GetFinishedAndLastMissions(), SelectAndStartConfigMission(), SelectAndStartRandomMission(), PerpetuumException()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), values(), ZoneArtifactRepository()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceZone(), SetSourceTeleport(), SetType(), TeleportDescriptionBuilder(), SetTargetZone(), SetTargetTeleport()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb(), FromRecord()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, if(), HandleRequest(), CorporationSearch, PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), Perpetuum.RequestHandlers, if(), HandleRequest(), AccountConfirmEmail()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), CharacterFittingPresetRepository(), GetAll(), Get(), Perpetuum.Robots.Fitting

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, BuildCommand(), if()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), CachedTechTreeService(), GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), OnConfirmClick(), InitializeComponent(), ConfirmSqlWindow(), Perpetuum.AdminTool.Views

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode, HandleRequest(), if(), using()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, ServerWideEpBooster, Initialize(), Perpetuum.Items, Activate(), AddProperty()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionStart(), if()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint, HandleRequest()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, DivideTicks(), Divide(), Average(), Perpetuum, Min(), Max()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs, GetInvite(), foreach()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, Perpetuum.RequestHandlers.Socials, SocialDeleteFriend, if(), HandleRequest(), using()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, PerpetuumException(), LoadAccount(), SignInSteam(), if()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, for(), if(), Perpetuum.Services.Relay, ToDictionary(), GoodiePack

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), FindMyStructure(), if(), for(), switch(), ReadMissionInProgressByRecord()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, Perpetuum.RequestHandlers.Markets, if(), MarketGetDefinitionAveragePrice(), HandleRequest(), PerpetuumException()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), HandleRequest(), if()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), HandleRequest(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, if()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), GetNodes(), GetPrices(), TechTreeInfoService

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, HandleRequest(), return(), switch(), GetMyKillReports, Perpetuum.RequestHandlers

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), EconomyNicFlowView(), Perpetuum.AdminTool.Views, OnFirstLoaded(), await()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, IHighScoreService, GetCharacterHighScores(), Perpetuum.Services.HighScores, UpdateHighScore(), GetHighScores()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), IsAdminCommand(), commandMethod(), IsAdmin(), CommandDelegate(), Perpetuum.Services.Channels.ChatCommands

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, if(), HandleRequest(), using()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, PopRelic(), Perpetuum.Services.Relics.Relics, SetAlive(), if(), ArenaRelic

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), UpdateActive(), ITeleportDescriptionRepository, Perpetuum.Zones.Teleporting, Insert()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, if(), HasDuplicatePointTypes(), RemoveResearchCost(), RemoveEnablerExtension(), RemoveTechTreeRow(), foreach()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, HandleRequest(), using(), if(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), FirearmWeaponModule(), Perpetuum.Modules.Weapons, AddProperty(), CheckAccuracy()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, foreach(), Perpetuum.Groups.Gangs, Stop(), RemoveInvite(), GetInvites(), OnGangDisbanded()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, if(), GetTeleportDescriptions(), AcceptVisitor(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, HandleRequest()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, if(), foreach(), SettingsLoader(), LoadSettingsFromFile(), Perpetuum.Common

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), Perpetuum.IDGenerators, CreateIntIDGenerator(), CreateLongIDGenerator(), IntIDGenerator()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), GetAll(), FlockConfigurationRepository(), Delete(), cast()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, PBSSetReimburseInfo, using(), if(), HandleRequest()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), if(), CategoryFlagsPickerViewModel(), MatchesFilter(), Perpetuum.AdminTool.ViewModels

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnError(), SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), CanApplyEffect(), AcceptVisitor()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCheckNick()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, foreach(), ActivityTypeOption(), ValidateStep1(), ScoringModeOption(), if(), OnPropertyChanged()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, ExpiringPBSDockingBase(), BuildStatusMessage(), OnFirst(), SendMailStatusAsync(), using(), if()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), _calculator(), Calculate(), Perpetuum.PathFinders, HeuristicCalculator()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetActivePresence(), if(), Perpetuum.Zones.NpcSystem.Reinforcements, HasActivePresence(), ToString(), GetAllActivePresences()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), IntrusionScannerAmmo(), ModifyCycleTime(), AcceptVisitor()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), DoTerraform(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming, Prepare()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, Perpetuum.Modules, UpdateProperty(), ArmorRepairModule(), AddProperty(), ArmorRepairerBaseModule(), AcceptVisitor()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary(), Perpetuum.Services.TechTree

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), HarvestLogEntry, Factory(), EnqueueHarvestLog(), Update(), Perpetuum.Zones

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), NewSeason(), catch(), LoadAsync(), NavigateToSeason(), OnPropertyChanged()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), SetCorePerTick(), if(), Perpetuum.Zones.Effects, CoTEffect

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Contains(), Clear(), IIndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, ListEnvironmentDescriptions(), CollectEnvironmentFromPosition(), IEnvironmentHandler, SampleEnvironment(), Perpetuum.Zones.Environments

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), foreach(), OnSpawned(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, CalculateEp(), Perpetuum.Modules, GathererModule(), if(), OnGathererMaterial()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, HandleRequest(), AccountUnban(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 833 - "Entity (Community 833)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, if(), HandleRequest(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, OnSubscribe(), Perpetuum.Services.Daytime, Subscribe(), Update(), if(), GetCurrentDayTime()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), Perpetuum.Zones.Teleporting, SelectMany(), if(), ToDictionary()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Factory(), Perpetuum.Items, GetAverageWorldPriceByComponents(), GetDefaultPrice(), LoadPrices(), GetAveragePrice()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, AwardPseudoThreats(), if(), AddOrRefreshExisting()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Clear(), Contains(), Remove()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), Perpetuum.RequestHandlers, HandleRequest(), GetDefinitionConfigDict(), GetDefinitionConfigUnits()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangInvite()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), OnCancelClick(), OnOkClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), GetHashCode(), ToString(), return(), IsBetween(), Perpetuum

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetCommon(), GetAllByDockingBase(), GetAllByCharacter()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), OnSpawning(), DoSpawning(), if(), ExpireWave(), CheckReinforcements()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), Perpetuum, action(), for(), using()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, Perpetuum.RequestHandlers.Zone, if(), using(), ZoneSetLayerWithBitMap(), HandleRequest()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRename()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, HandleRequest(), ChannelCreateForTerminals(), foreach(), Perpetuum.RequestHandlers.Channels, if()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, PerpetuumException(), HandleRequest(), AccountBan(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetMaxRegisteredCount(), CharactersRegisterHelper(), Perpetuum.Zones.PBS, ReloadRegistration(), GetRegisteredCharacters()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, IIPAddressesProvider, Open.Nat.Utils, GatewayAddresses(), DnsAddresses(), UnicastAddresses()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, foreach(), catch(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, PresenceFlocksViewModel()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), using(), if(), foreach(), DrawEnvironmentWithMirrorAndTurns()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), ProduceDirection()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions, using(), if(), HandleRequest()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, SetActivePresence()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), TryGetRobotFromZone(), foreach(), switch()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), ToCharacter(), Perpetuum.Accounting.Characters, if(), GetCharacterIDs()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), MoveLayerFile(), Perpetuum.IO, CreatePath(), CreateLayerPath()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, HandleRequest(), PerpetuumException(), KioskInfo, Perpetuum.RequestHandlers.Zone, if()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcPlaceSafeSpawnPoint, using(), AddSafeSpawnPoint(), HandleRequest()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, CleanupAllAttackers(), foreach(), SpreadAggro(), NpcReinforcementSpawner(), UpdateAggro(), if()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), if(), ZoneGetZoneObjectDebugInfo()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, RespecToken, if(), Perpetuum.Items, PerpetuumException(), Activate()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, GangRepository(), foreach(), NotImplementedException(), InsertMember(), PerpetuumException(), if()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), HandleRequest()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), SetParameter(), if(), foreach(), Execute(), ExecuteHelper()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, Perpetuum.AdminTool.ViewModels, OnModuleDefinitionChanged(), CategoryFlagsMask(), RobotTemplateSlotViewModel(), while(), PopulateModulePicks()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), if(), foreach(), CheckInactivePlayers(), PassiveHackingSAP(), UpdatePlayerScores()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, if(), catch(), foreach(), RefreshFilter(), RebuildPickItems(), OnPropertyChanged()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), Perpetuum.Data, Prepare(), InDoubt(), Commit(), _onCommit()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, CreateMemberInZone(), RespawnAllDeadNpcs(), if(), NormalFlock(), Log(), ModifyRespawnMultiplier()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, GetInsurancePrice(), if(), InsuraceFacility(), return(), InsuranceBuy(), foreach()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, IAccountRepository, GetBySteamId(), Get(), GetAccessLevel()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), Perpetuum.RequestHandlers, if(), PerpetuumException(), HandleRequest()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), if(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRemoveFacility()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, ProductionLineStart(), using(), HandleRequest(), if()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, if(), MissionDeliver()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, foreach(), CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), Message(), ToBytes(), Perpetuum, ToString()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetSave(), SendAllPresetsToCharacter()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, if(), Factory, RegisterCreator(), TryCreate(), Perpetuum

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), AddTemplateRelationRowWindow()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithDuration(), if(), BeamBuilder(), WithTargetPosition(), WithSourcePosition(), WithPosition()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, OnAction(), Perpetuum.Modules, if(), CoreBoosterModule(), ConsumeAmmo()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), AddKeyWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), if(), AcceptVisitor(), ArmorHardenerModule, Perpetuum.Modules.EffectModules

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), GetByTargetDefinition(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, if(), NeuralyzerModule(), foreach(), OnAction()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, GetPresences(), Perpetuum.Zones.NpcSystem.Presences, CreatePresence(), AddPresence()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), InitializeComponent(), if(), EconomyInsuranceView(), Perpetuum.AdminTool.Views

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, if(), AutoMarketView(), OnFirstLoaded(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), DisplaySlopesFromBuffer(), if(), ExecuteTerraforming(), return(), CalculateBufferOffset()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): IState.cs, _onEnter(), Create(), IState, Perpetuum.StateMachines, _onExit(), _onUpdate()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest(), using()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, if(), GetBossInfoByFlockID(), CreateBossInfoFromDB(), NpcBossInfoBuilder()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), Perpetuum.RequestHandlers.Production, HandleRequest(), foreach(), ProductionInProgressCorporation()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), catch(), EventListenerService(), lock(), if(), PublishMessage()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell(), ToDictionary(), FeedWithItems(), GetDebugInfo(), PBSActiveObjectAction()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), ToDictionary(), Init(), for(), Factory(), Perpetuum.Services.ProductionEngine

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementNpcScore(), IncrementPlayerScore(), OnTakeOver(), Perpetuum.Zones.Intrusion, OnDamageTaken(), foreach()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, RandomResearchKit(), if()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, Perpetuum.Services.Looting, GetFlockLootInfos(), GetNpcLootInfos(), GetIntrusionLootInfos()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), if(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportDelete()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, if(), MissionReset(), using(), HandleRequest()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), OnItemCountChanged(), Perpetuum.AdminTool.Packages, OnNameChanged(), OnSeasonCountChanged()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), PollAnswer, using()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, CreateBeam(), catch(), LargeHarvesterModule(), if(), Perpetuum.Modules, DoHarvesting()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddMany(), AddWithStack(), if(), Perpetuum.Services.Looting, foreach()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), AccountDelete(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), Perpetuum.Zones, Update(), MiningLogEntry, while(), Factory()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, CreateFlockConfigurationBuilder(), for(), DirectPresence(), LoadFlocks()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), fixed(), if(), Update(), Perpetuum.Threading

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Stop(), Start(), Perpetuum.Threading.Process, IProcess

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), UnlockSpark(), SparkHelper(), SetSparkState()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, Perpetuum.RequestHandlers.Production, ProductionLineSetRounds(), if(), using(), HandleRequest()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), for(), foreach(), CreateTerrainDataFilename(), while(), LayerFileIO()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, Perpetuum.RequestHandlers.Characters, LoadCwData(), HandleRequest(), CreateCharacterWizardData(), CharacterWizardData()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionFlush()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), if(), Exception(), Discover(), foreach(), catch()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent(), if()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, HandleRequest(), using(), foreach(), CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), TrainingArtifactLootGenerator(), ArtifactLootItems()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Identifier(), Of(), Perpetuum.AdminTool.Editing, OfNullableInt(), OfNullableLong()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel(), LoadAsync(), Refresh()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ProximityProbeRemove

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), Position(), return(), Perpetuum.EntityFramework, ToGenxyString()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, if(), ClearPlantBlocking(), for(), DamageToPlantOnArea(), IsPassable(), IsBlocked()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, using(), if(), HandleRequest()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints(), using()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), if(), Update(), while(), RiftSpawnPositionFinder()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, using(), if(), ProximityProbeRegisterSet(), HandleRequest()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, if(), DefaultZoneUnitReader(), GetAll(), foreach(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), Module(), foreach(), if(), ApplyRobotPropertyModifiers(), AddProperty()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), AddProperty(), Perpetuum.Modules.EffectModules, SetupEffect(), CalculateCorePerTick()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneForceDeconstruct, using()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), FillModuleActivators(), ToAggressorAI(), Update(), ToHomeAI()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), GetKioskInfo(), if()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, SetOffer(), TransferItems(), SendFinishCommand(), GetItems(), Factory()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), IntrusionSAPGetItemInfo, HandleRequest(), PerpetuumException()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), foreach(), HandleRequest(), MarketFlush(), Perpetuum.RequestHandlers.Markets

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, CompareTo(), while(), VisitGravelLayer(), VisitLiquidLayer(), VisitOreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert(), Update(), DefaultZoneUnitRepository()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Search(), Open.Nat.Discovery, AnalyseReceivedResponse(), ISearcher, Receive()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), ItemRepairer, Perpetuum.Items, Visit(), foreach()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, if(), OnStateChanged(), Perpetuum.Host, catch()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators, AddGenerator(), GenerateArtifacts()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), using(), TransportAssignmentTake, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), if(), CheckDeploymentAndThrow(), GetThis(), IsDetected(), UpdateVisibility()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Contains(), Clear(), TryGetValue(), Perpetuum.Collections, CopyTo(), ContainsKey()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), if(), ToDictionary(), CorporationDocumentConfig(), DeleteAllRegistered(), CorporationDocument()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), using()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), RandomFlockSelector(), if(), foreach(), Perpetuum.Zones.NpcSystem.Presences

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), Perpetuum.Modules.EffectModules, GetProperties(), ShieldHardenerModule(), UpdateAllProperties()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), Perpetuum.AdminTool.Editing, ChangeQueue, Clear(), AddNewEntityName()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), ExportScriptViewModel(), CopyToClipboard(), if(), Perpetuum.AdminTool.Export

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), InvulnerableEffect, Perpetuum.Zones.Effects, OnTick(), OnRemoved()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, foreach(), Pack(), Perpetuum.Items, if(), ItemPacker, PerpetuumException()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, InsertToDb(), Converter, Convert(), GetAllByCharacter(), DeleteFromDb()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository, Init(), Perpetuum.Robots.EquipmentSets

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), CorporationInviteReply(), if(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, foreach(), UpdateChannel(), LeaveChannel(), if(), ChannelManager(), DiscordIntegrationMessage()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, Perpetuum.Zones.Teleporting, GetWorldTargets(), foreach(), if(), TeleportWorldTargetHelper()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), if(), Dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, ProcessNpcThreats(), Perpetuum.Zones.NpcSystem.AI, if(), BodyPullThreatHelper(), Visit()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), FieldTerminalInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onError(), Perpetuum.Reactive, _onCompleted(), _onNext(), AnonymousObserver()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), OnError(), AcceptVisitor(), ModifyValueByReactorRadiation()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, AddProperty(), OnApplyingEffect(), CanApplyEffect()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), AccountGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), NewTemplateWindow(), InitializeComponent(), OnCreateClick(), Perpetuum.AdminTool.Views

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, CreateSapAttackersSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, for(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, if(), OnPropertyChanged(), HasValue(), TranslationRow

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, foreach(), Generate(), CompositeLootGenerator(), GetInfos(), Perpetuum.Services.Looting

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), HighScoreService, where()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetAlive(), incrementLifeSpan(), if(), SetLoots(), PopRelic(), using()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete(), using()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), if(), Perpetuum, PerpetuumException(), Argument()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceFactionStandings(), foreach(), using()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSetDefenseThreshold

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, PackagesView()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), Factory(), FromDictionary(), action(), Perpetuum.Zones.NpcSystem.Flocks, WithIDGenerator()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, ProductionInsuranceBuy(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), GetPlayer(), Perpetuum.Zones, SendMessageToPlayers(), ToPlayerOrGetOwnerPlayer(), GetPlayerOrThrow()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, HandleRequest(), RemoveAmmo(), Perpetuum.RequestHandlers, using(), if()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), HandleRequest(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, IsVisible(), InsertAveragePrice(), GetAveragePriceByMarket(), GetBaseEid(), Perpetuum.Services.MarketEngine, CreateCollector()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketGetInfo

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), NewEntityWindow(), OnCreateClick(), OnCancelClick()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), PlaceOneType(), SendDrawFunctionFinished()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, BuildCommand(), Perpetuum.Common.Loggers, Log(), PerpetuumException(), if()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostRefinery, OutpostPrototyper, OutpostMill

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), UpdateGlobalPurchaseCount(), PerpetuumException(), ItemShop(), if(), GetAll()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, if(), GangInviteInfo(), ForceRemove(), Update()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Add(), Perpetuum.Timers, TimerList, Update()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, return(), Perpetuum.Zones, Get(), GetNameByZoneId()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, EnumIntConverter, if(), ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, Perpetuum.Zones.ProximityProbes, GetNoticedUnits(), UpdatePlayerVisibility(), ProximityProbe, AcceptVisitor(), OnUnitsFound()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, Perpetuum.Groups.Gangs, IGangInviteService, GetInvites(), AddInvite(), RemoveInvite()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, AddEffect(), IZoneEffectHandler, OnEnterZone(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): Logger.cs, Perpetuum.Log, DebugInfo(), Exception(), Error(), DebugWarning(), Logger()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterDelete()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), InitializeComponent(), OnReloadClick(), OnCloseClick(), Perpetuum.AdminTool.Views

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ClearTrade(), AddTrade(), Perpetuum.Services.Trading, GetTrade(), ITradeService

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), HandleRequest(), foreach(), TechTreeResearch, Perpetuum.RequestHandlers.TechTree

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, Visit(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitTeleport(), VisitMobileTeleport(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), using(), ForceDockAdmin(), Perpetuum.RequestHandlers, ForceDock

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Equals(), if(), AcceptVisitor(), TerrainLock(), Perpetuum.Zones.Locking.Locks

### Community 942 - "Entity (Community 942)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, ActiveEnergyState(), foreach(), EnergyStateFactory(), WarmUpEnergyState(), if(), PBSArmorRepairerNode()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), Create()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, foreach(), CorporationDocumentOpen

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), AppSettingsStore, Perpetuum.AdminTool.Settings, Load(), if()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Exit(), UpdateHostile(), ToRetreatCombatDroneAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LOSResult, LineOfSight(), for(), GetAltitude(), CylinderIntersection(), Perpetuum.Zones

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, if(), CreateInfoDictionaryForProximityProbe(), GetThis(), GetVisibleUnits(), UpdateVisibility()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), if(), Perpetuum.Zones.PBS, Update()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, Perpetuum.EntityFramework, DefinitionConfig(), if(), ToDictionary()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, CalculateGridSize(), Grid, Size()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, HandleRequest(), UpdateNews, using()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), HandleRequest(), MailMoveToFolder, Perpetuum.RequestHandlers.Mails

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem, using(), HandleRequest()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), GetCredit(), CharacterCreditService

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations, using()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, EnableSelfTeleport()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), var(), while(), LoadAutoMarketRowsAsync()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Start(), if(), AddInvite(), GangInviteService(), Update()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfig(), CustomRiftConfigReader(), Destination(), if(), GetById()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), HandleRequest(), TransferData(), Perpetuum.RequestHandlers

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, new(), AutoMarketRepository(), if(), while(), using()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), if(), return(), Update(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, if(), Perpetuum.RequestHandlers.Zone

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, IRelayStateService, SendStateToClient()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), EPBonusEventService(), Dispose(), if(), Init()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), using(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, VisitGravelLayer(), LayerVisitor

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, GetRifts, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentRetrieve, HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), InvokeAsync(), if(), GetWebResponse(), SoapClient()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, AddPresence(), CreatePresence(), foreach(), PresenceManager(), if()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), if(), IsInAssignment(), PrintDebug(), GetLootItems()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), Perpetuum.Network, catch(), fixed()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, WreckBeamBuilder(), Build(), GetWreckBeamType()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Build(), Perpetuum.Units, foreach(), UnitPropertiesUpdatePacketBuilder()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnAction(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnError()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), if(), foreach(), HasAccess(), return()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), With(), SetID(), Build(), FlockConfigurationBuilder()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountCreate(), if()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo, if(), HandleRequest()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): Observer.cs, Observer, Perpetuum.Reactive, Subscribe(), OnError(), Dispose()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, Perpetuum.Host.Requests, RequestHandlerProfiler(), IRequestHandler, HandleRequest()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), using(), MissionAdminTake(), Perpetuum.RequestHandlers.Missions

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState(), CheckPvpState(), CheckFieldTerminalRange()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), AcceptVisitor(), Perpetuum.Containers, LimitedBoxContainer

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, if(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, if(), BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Create(), ItemPropertyModifier(), if(), switch(), Modify()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDeleteFolder

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact(), TrainingZoneArtifactRepository

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, RemoveFromContainer(), CheckGlobalLimit(), CreateTargetItem(), Perpetuum.Services.ItemShop, ToDictionary()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), Perpetuum.Zones.Terrains, for(), if()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), Perpetuum.Services.EventServices.EventMessages, GetMessage(), NpcMessage()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, if(), OnPresenceExpired(), InterzoneRoamingPresence(), OnFlockRemoved(), InterzonePresence()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), Perpetuum.Data, ToEnumerable(), while()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Packet(), Build(), ErrorPacketBuilder()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), PopulatePicks(), RebuildSlots(), LoadFromGenxy(), if()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), if(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), Dispose(), catch(), PlayerMoveChecker(), PlayerMoveCheckQueue()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), Perpetuum.Zones.Artifacts, ToString()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToInactiveAI(), InactiveAI()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterIsOnline()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), GetEffect(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetWeatherMessage()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionGetOptions()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, catch(), Start(), Stop(), if()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone, HandleRequest(), IsGroundTypeFilled()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), return(), ToString(), Perpetuum, GetHashCode()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), Perpetuum.Collections, LazyLookup(), GetEnumerator()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), SendToOne(), GetMember(), SendToAll(), Channel()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, CheckResult(), GetRandomPos(), RandomWalkableOnCircle()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), OnDead(), AppendTopScoresToPacket(), GetWinnerCorporationEid(), DestructionSAP()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, if(), CollectReprocessSession(), Reprocessor(), ReprocessQuery(), RealMaxSlotsPerCharacter()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody, using()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, Generate(), NullLootGenerator, GetInfos()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete(), if()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, HandleRequest(), ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, if()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, HandleRequest(), using(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate(), if()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCleanUp()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearch(), using()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), Enter(), ToRetreatCombatDroneAI()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), using(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRepair(), using()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Log(), ColoredConsoleLogger(), Perpetuum.Log.Loggers

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), GetAll(), CorporationFittingPresetRepository()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Account, ToDictionary(), ForceConfirmEmail(), Perpetuum.Accounting

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, TryGetPlayer(), IZoneManager, GetPlayer(), Perpetuum.Zones

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Convert(), ConvertBack(), LongToForegroundConverter, Perpetuum.AdminTool.Common

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), CachedRobotTemplateReader(), Perpetuum.Items.Templates, Init()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, if(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, Perpetuum.AdminTool.Common, ConvertBack(), Convert()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), ProcessManager(), if(), StopProcess(), foreach()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetAltitude(), GetValue()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadAggregateFieldsAsync(), LoadAllSetsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ForceStanding(), using()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, using(), JumpAnywhere(), HandleRequest()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), using(), HandleRequest()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), SendSafeSpawnPoints()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, HandleRequest(), Perpetuum.RequestHandlers, catch(), foreach()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, StackSelection

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnAreaUpdated(), Layer(), for(), OnUpdated(), OnUpdating()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, Clear(), Add(), IBeamService

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), if(), ExtensionReader(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach(), MissionAdminListAll()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), Perpetuum.Services.MarketEngine, MarketAveragePriceEntry()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), Perpetuum.RequestHandlers, AddNews, using()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), CorporationHangarLogClear, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), LoadAllAsync(), FlockLoad, FlockSummary, Perpetuum.AdminTool.Npc

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionSiteInfo, if()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), AddProperty(), if(), GetTargetsByPosition()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), MineralScanResultUploadFromItem, Perpetuum.RequestHandlers, HandleRequest()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), HandleRequest(), for(), Perpetuum.RequestHandlers

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Update(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), LoadItemOrThrow(), if(), Perpetuum.Items.Helpers, PerpetuumException()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), lock(), DamageProcessor(), ProcessDamage(), OnRequipUnit()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), Find(), FindClosestWalkable(), CheckResult()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationForceInfo

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), Perpetuum.Modules, GangModule(), AddProperty()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), HandleRequest(), CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, if(), WriteLog(), foreach(), AddLogEntry(), ContainerLogger()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), LootInfo(), Open(), Perpetuum.Items

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSiteSetEffectBonus

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), if(), IsHostile(), IndustrialTurret(), Kill()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ScanItems(), ItemScannerModule(), BuildScanResultPacket(), HandleOffensivePVPCheck(), Perpetuum.Zones.Scanning.Modules

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, HandleRequest(), ProductionRefine(), Perpetuum.RequestHandlers.Production, using()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, Perpetuum.Containers.SystemContainers, return(), Create()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), Perpetuum.Zones.Terrains.Materials, ItemInfo(), MaterialInfo

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), HandleRequest(), GoodiePackRedeem(), Perpetuum.RequestHandlers

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, Log(), _logger(), DelegateLogger()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), foreach(), CompositeLogger(), Perpetuum.Log.Loggers

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), GetValueByPlantType(), switch(), Perpetuum.Modules.ModuleProperties

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleEnvironment, using()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverSingleMission(), DeliverMissionByRequest(), GenerateDeliveryHelpers(), PerpetuumException()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), HandleRequest(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), LoadExtensionCategories(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, AddSetMemberViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), MatchesFilter(), foreach()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), AddProperty(), FieldEccmEffectGenerator(), if()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), ExtensionFreeLockedEp()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), CheckDockedState(), IContainerAccessChecker, Perpetuum.Containers, switch()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), ExtensionHistory(), GetExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, catch(), OnPropertyChanged(), TryAdd(), if(), foreach()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), CreateBeam(), Perpetuum.Modules.Terraforming, using(), OnAction()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneKillNPlants

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationRename()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentCancel

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader, GetAllBySparkID()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), foreach(), CharacterList(), Perpetuum.RequestHandlers.Characters

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader, GetAll()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, GetCharacterSocial(), Perpetuum.Services.Social, if(), SocialService

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), Perpetuum.RequestHandlers.Zone, if(), Visit()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSBreakConnection

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), Perpetuum.RequestHandlers, BaseSelect, HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), _converter(), Perpetuum.Converters, Convert()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Perpetuum.Collections.Spatial, foreach(), for(), Query()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, for(), UpdateControlInfoWithinRange(), if(), using(), ProcessCircleHardEdge()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), GetCredit(), Perpetuum.Accounting.Characters, ICharacterCreditService

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetGroupInfos(), GetNodes(), Perpetuum.Services.TechTree

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToString(), ExtensionInfo(), ToDictionary()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, OnUpdate(), PBSActiveObject(), LazyInitCycleTime(), PBSActiveObjectAction(), Perpetuum.Zones.PBS

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), CompositeArtifactReader(), AddReader()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), IArtifactRepository, InsertArtifact()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, GetArtifacts(), Artifact()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), Deploy(), GateDeployer(), Perpetuum.Zones.Gates

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, CanRefresh(), AutoMarketStatisticsViewModel(), RefreshAsync(), Translate(), Perpetuum.AdminTool.ViewModels

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, if(), foreach(), OnOrderTypeFilterChanged(), CanRefresh(), ApplyFilter()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, Perpetuum.Zones.Artifacts, ArtifactLoot(), GetLootItemBuilder()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), GetHashCode(), Perpetuum.Items, ToString(), ToDictionary()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, switch(), ZoneClearLayer, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, SetRobotTint

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, SignOut, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if(), AcceptVisitor()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketStateRequestHandler()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Update(), Start(), NullMovement

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, while(), RobotTemplateRelationRepository(), LoadAllAsync()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Scanner(), Factory()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, Build(), if(), EffectPacketBuilder()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, OnPeriodOver(), if(), AlarmSwitch(), foreach(), RegisteredPlayer()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), using(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), lock(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionHistory, if()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), HandleRequest(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, GetByDefinition(), DefaultPropertyModifierReader, Init()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, GetOrThrow(), GetContainersWithItems(), Container

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Multiply(), ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), foreach(), ZoneDisplayMissionRandomPoints()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, RobotTemplatesModule, Load()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, if(), IsPassed(), GlobalTimer()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, catch(), LogExceptions(), Perpetuum, if()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), Perpetuum.Services.Mail, TrackedMail, toDictionary()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Intrusion

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, MarketInsertStats, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), Perpetuum.EntityFramework, EntityFactory(), if()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Builder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), TransactionLogEvent

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), NpcLootRepository(), LoadAllAsync(), Perpetuum.AdminTool.Loot

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), ProductionCancel(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll(), foreach(), HandleRequest()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), PBSConnection(), GetHashCode(), if(), WriteLog()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Perpetuum.Builders, builder(), AnonymousBuilder(), Build()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), ZoneDrawBeam, Perpetuum.RequestHandlers.Zone

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), FiniteStateMachine, Update(), Perpetuum.StateMachines

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, HandleRequest()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, HandleRequest()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), HandleRequest(), PollGet, Perpetuum.RequestHandlers

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), if(), OnMineralScanned()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, Initialize(), AddProperty(), Perpetuum.Zones.RemoteControl

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), HandleRequest(), CorporationCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationCeoTakeOverStatus(), HandleRequest()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, OnSummonSuccess(), NpcEgg, Perpetuum.Zones.NpcSystem, Initialize()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategy, DoTeleport(), ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates, if()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, Create(), Build(), Validate()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), GetNodes(), CachedTechTreeInfoService()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), ArgumentNullException(), Open.Nat.Utils, IsTrue(), IsNotNull()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, if(), ZoneSOS(), HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, Ground(), GetRandomPosition(), GetCenter(), Point()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, Perpetuum.RequestHandlers, foreach(), using(), while(), HandleRequest()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), _onNext(), WeatherEventListener(), Perpetuum.Services.Weather

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), if(), Perpetuum.Services.Relay, Update()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), DiscordIntegrationHandler(), if()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories, GenerateTerritoryDictionary(), foreach(), HandleRequest()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnAction(), OnStateChanged(), AcceptVisitor(), CanApplyEffect()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelLeave(), if()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Load(), if(), Perpetuum.Bootstrapper.Modules, RelicsModule

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator(), if(), GenerateArtifacts()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), Perpetuum.Zones.PBS.ProductionNodes, Init(), AddToDictionary(), OnConnectionCreated()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), ActiveEnergyState(), WarmUpenergyState(), EnergyStateFactory(), PBSFacilityUpgradeNode()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootGenerator(), RelicLoot(), if(), RelicLootItems(), GetLootItemBuilder()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, MassMail, ToDetailedDictionary(), Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, CharacterTransferCredit, if(), HandleRequest()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Perpetuum.Items, Activate(), CalibrationCapsuleRecord()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingRewardRepository(), TrainingReward()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), CharacterSearch, Perpetuum.RequestHandlers.Characters

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, if(), HandleRequest()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), using(), if(), catch(), Init()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, Perpetuum.Services.Social, FriendInfo(), ToString(), ToDictionary()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentDelete

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior(), RemoteControlledTurretBehavior(), switch(), Create()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterNickHistory, HandleRequest(), foreach()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), CalculateValue(), Perpetuum.Modules, TryGetMiningAmmoModifier(), AddProperty()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, ICharacterExtensions, Get(), Remove()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToDictionary(), Perpetuum.Groups.Corporations, ToString()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, FindNextRoamingPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, Update(), IsAllNotIdle()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), catch(), GetStaticZoneEffects()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, DelegateLogEventFormatter(), _formater(), Format()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), RequestStarterRobot, HandleRequest(), Perpetuum.RequestHandlers

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteChar(), for(), if(), WriteHexInteger(), GenxyWriter()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, ToString(), int(), if(), GetHashCode()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), Update(), ToRetreatIndustrialDroneAI()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), SlopeLayer(), CheckSlope(), UpdateSlopeByArea(), UpdateSlope()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), ITaggable, GetTagger(), Perpetuum.Units

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionDelete(), HandleRequest()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), SpawnRift(), FindSpawnPosition(), RiftManager(), PveRiftSpawnPositionFinder()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, Build(), if(), TrainingRewardBuilder()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneNpcFlockSetParameter

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition(), IRoamingPathFinder

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), foreach(), if(), Perpetuum.Robots

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, GangInfo(), if(), HandleRequest()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Dock, Perpetuum.RequestHandlers.Zone, using()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest(), MissionSpotPlace

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), InitializeComponent(), ExportScriptWindow()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), ConnectionSettings, if(), Perpetuum.AdminTool.Settings

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationPayOut

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Clear(), foreach(), HandleRemovedCacheItem(), DateTimeOffset(), Perpetuum

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, HandleRequest(), Ping, Perpetuum.RequestHandlers, if()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), PBSEnergyWell(), if(), foreach(), SaveToDb()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, HandleRequest(), if()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationTransfer, using()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, TrainingKillSwitch, if()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Enter()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTargetProduction(), Visit_MissionStructureTarget()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), switch(), if(), GenxyException(), CanUse()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), RobotTemplateList()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, INotifyLayerUpdated, LayerAreaUpdated(), LayerUpdated()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), return(), WallHealerDeployer(), InitMedicine(), if()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Activate(), Perpetuum.Zones.Teleporting, ToDictionary(), AcceptVisitor(), GetTeleportDescriptions()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic, HandleRequest()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RobotEmpty

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, return(), catch(), DecorHandler(), SetDecor(), if()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, GetBlockingHeight(), CheckConsistency(), ToString(), return(), PlantRule()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, foreach(), if(), IsNullOrEmpty()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), AcceptVisitor(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, Perpetuum.RequestHandlers.Zone, foreach(), ZoneRemoveByDefinition, HandleRequest()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), Perpetuum.AdminTool, OnStartup(), Shutdown()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, Visit(), foreach(), if(), PriceCalculator(), ItemPriceHelper()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationMyStandings()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, RecordActivity(), OnCharacterLogin(), Perpetuum.Services.Seasons

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, Perpetuum.RequestHandlers.Missions, using(), HandleRequest(), MissionAbort()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationSetColor

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), ZoneMakeGotoXY()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, using(), RedeemableItemActivate(), HandleRequest()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, EpForActivityDailyLog, HandleRequest(), Perpetuum.RequestHandlers, foreach()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), if(), Perpetuum.Services.Sparks, UnlockedSpark()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, SendStandingToDefaultAlliances(), GetStanding()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem, LoadAsync(), IN(), for()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, CanDeploy(), if(), AreaBombDeployer(), Perpetuum.Deployers

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), PerpetuumException(), if(), CreateDeployableItem(), Perpetuum.Deployers

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), switch(), Perpetuum.Groups.Corporations, GetOrAddCorporation(), Factory()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), ToString(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), ZoneExtensions, Perpetuum.Zones, FindContainerOrThrow(), foreach()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), IsPassable(), Generate(), Perpetuum.Zones.Terrains, Build()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Perpetuum.Services, ArtifactRefresher, DoRefresh(), Update()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, Perpetuum.Zones.Blobs, UpdateBlob(), ApplyBlobPenalty(), IBlobHandler

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), TryInvokeCommand(), WriteLogToDb(), ParseAdminCommand(), if()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, TryGetValidPosition(), ValidateMessage(), return(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Perpetuum.Units.DockingBases, Visit(), UndockSpawnPositionSelector

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), if(), PerpetuumException(), NotImplementedException(), SparkTeleportRepository()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocess(), using()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), Perpetuum.RequestHandlers, SelectActiveRobot(), HandleRequest()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), Update(), TurretAI(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, HandleRequest(), ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, using()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), LoadMaterials(), GetMaterialInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), Wallet(), ToString(), GetBalance(), Perpetuum.Wallets

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Update(), ReturnToHomePosition(), Exit()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, GetMaterialLayer(), ITerrain, GetLayerByType()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), BaseGetInfo()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, foreach(), if(), RandomCalibrationProgram(), SetComponents(), CollectComponentsFromMission()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData, Create()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateSessions(), foreach(), if(), MeasureUpdate(), UpdateUnits()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, AddProperty(), DetectionModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), ToDictionary(), OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), return(), for(), if(), GetNames()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), IsRelated(), foreach(), AddEffectModifier()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Unpack(), Visit(), ItemUnpacker, Perpetuum.Items

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), CheckEnablerEffect(), foreach(), DoExtractMinerals(), DrillerModule()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), InitStateMachine(), GrowingNPCBasePresence(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), IPropertyModifierCollection, TryGetPropertyModifier()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateOreNPCSpawn()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceConfiguration(), DirectPresenceConfiguration(), ToString()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), Perpetuum.RequestHandlers, RequestInfiniteBox, HandleRequest()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockDelete(), using()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MailDelete

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), ItemCountOnZone(), if(), Perpetuum.RequestHandlers

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), Perpetuum.Robots.Fitting, Insert(), Delete(), if()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility(), using(), OnPBSStopFacility(), catch()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, Init(), ProductionComponent(), ItemResearchLevelFilter()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelKick()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode(), Execute()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, ArgumentNullException(), if(), GetObjectData()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), if(), foreach(), catch()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), if(), foreach(), MiningLogHandler()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, OnPropertyChanged(), if(), catch(), TryAdd()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Update(), Perpetuum.Zones.Movements, foreach()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, return(), for()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onCompleted(), _onRollback()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters(), HandleRequest()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord(), foreach()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, ToString(), SAPInfo()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), HarvestLogHandler(), foreach(), if()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, ToDictionary(), PunchBag

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), CharacterGetNote, Perpetuum.RequestHandlers.Characters

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), if(), NotOfTypeHolder(), foreach()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Perpetuum.EntityFramework, Visit()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), OnPropertyChanging(), CalculateValue()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, DecorCategoryList, HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, QuadTreeItem(), Remove()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), CharactersOnline(), Perpetuum.RequestHandlers.AdminTools

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters, HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, AllianceGetDefaults(), HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), if(), ItemSupply(), GetSuppliedItem()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetItem(), SetInvolvedCorporation(), SetContainer()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, EnqueueAccount(), ILoginQueueService

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Log(), Perpetuum.Log

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, foreach(), if()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, foreach(), GetArtifacts()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), if(), SendMail(), MailEventReport()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), CompareTo(), AddIndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), FreeRoamingPathFinder(), Node(), if()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create(), IMineralNodeGeneratorFactory

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Factory(), Update(), Stop()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), for(), if(), Perpetuum.Zones.Terrains

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, GetZone(), if(), foreach(), ContainsZone()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog, HandleRequest()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), Remove(), Perpetuum, ToInsertString()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), if(), Open.Nat.Upnp.Messages.Responses

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationAlias()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, using(), EconomyRepository(), return(), if()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), ComputeChanges(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, Init(), if()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, Update(), InitSelector()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceQuery()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, GetCommandByText(), Commands()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), LockHostile(), Turret(), IsHostile()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), IZoneEffectRepository, Perpetuum.Zones.Effects.ZoneEffects

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForgeQuery()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), SignInRequestHandler(), LoadAccount(), Perpetuum.RequestHandlers

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), SparkList(), Perpetuum.RequestHandlers.Sparks

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, HandlePBSEvent(), Perpetuum.Zones.PBS

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), CreateDeployableItem(), Perpetuum.Zones.PBS

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), foreach(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), Perpetuum.Items.Templates, Create(), OnBuild()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, HandleRequest(), Quit, Perpetuum.RequestHandlers

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, ChannelListAll(), HandleRequest()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, HandleRequest(), ProductionRepairQuery(), Perpetuum.RequestHandlers.Production

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinList()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionGetSupply

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, return(), CompareTo()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, CleanExpiredThreats(), lock(), PseudoThreatManager(), foreach()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), TryGetPlayer(), if()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Get(), Contains(), Perpetuum.Services.Sessions

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, AccountEpForActivityHistory(), HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), AccountCreditHandler(), ProcessCreditQueue(), if()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceList

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, ZoneMoveUnit(), HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), catch(), if(), Perpetuum.Data

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SendProgressToPlayer(), SiegeItem(), if()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, Build(), TerrainLockParametersPacketBuilder()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock(), VisitLock()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), ZoneSelfDestruct(), Perpetuum.RequestHandlers

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), MarketListFacilities(), Perpetuum.RequestHandlers.Markets

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), if(), foreach(), Perpetuum.Items.Templates

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest(), foreach()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), MarketGetMyItems(), Perpetuum.RequestHandlers.Markets

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, Perpetuum.Units, if()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), LiquidLayer()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, IUnitVisibility, GetLineOfSight()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), Perpetuum.Modules, OnAction()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), Perpetuum, if(), GetHashCode()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AcceptVisitor(), Perpetuum.Modules, AddProperty()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), CreatePortMappingRequestMessage()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelList()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), FleeAI(), if(), StartRetreatPath()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Convert(), Perpetuum.Converters

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, CorporationListMyApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadAllPackagesAsync(), LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages, LoadPackageItemsAsync()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, GetAlliedTurretsByPlayers(), foreach(), GetGangMembersByGangId()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetQueueLength

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Stop(), if(), Perpetuum.Host

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence(), IFlockConfigurationRepository

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateIsland

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, ToDictionary(), Points()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners, Scan()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, NullArtifactGenerator

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), OnApplyingEffect(), EffectModule(), SetupEffect()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackList()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, IRobotTemplateRepository, DeleteByID()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), Perpetuum, return()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayClose()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, ZonePBSTest, HandleRequest()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit, OnUpdate()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, Build(), ProxyBuilder()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), IBuilder, Perpetuum.Builders

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), LazyDictionary(), GetEnumerator(), Remove()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), GetExpiredVolunteers(), VolunteerCEOService(), SendVolunteerStatusToMembers()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), VolunteerCEORepository(), PerpetuumException(), GetAll()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), UseItem, Perpetuum.RequestHandlers.Zone

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, AlarmStart, HandleRequest()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Robot, Build(), GetOrThrow()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), Perpetuum.AdminTool.Entities, CategoryFlagsNode, ParentOf()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, if(), Factory(), Collect()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), GetDecalibration(), foreach(), if()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), OnDispose(), Create(), OnCompleted()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultAlliances()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, SystemInfo, HandleRequest()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Diagonal(), Contains(), Position()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, Perpetuum.Services.Trading, GetTradeInfo(), ItemTradeInfoBuilder, ToDictionary()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), Perpetuum, if()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAll()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), ToString(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), Behavior(), NeutralBehavior(), PassiveBehavior()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownState()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), Perpetuum.Services.Relay, SendStateToClient(), ConfigOnlyAllowAdmins()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), GetAllByCorporation(), ToDictionary(), ConvertTo()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), if(), Perpetuum.EntityFramework, Clear()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), ContainerAccessChecker(), CheckAccess(), Visit()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), SetWithAbsoluteExpiration(), Set(), return()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), GetNextPresence(), for(), NpcReinforcements()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DefaultLogEventFormatter, switch()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), ExplosionRadiusProperty(), AddProperty(), if()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), if(), WriteLog(), AttackCombatDroneAI()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), Perpetuum, foreach()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, Perpetuum.Accounting.Characters, SetCharacter(), SetInvolvedCharacter()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, GetThresholds(), GetSetIdsForDefinition(), Init()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, Perpetuum.Zones, UseItem()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), Perpetuum.RequestHandlers.Characters, _characterFactory(), HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, ICustomDictionary, GetDictionary(), Perpetuum, catch()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent, HandleRequest()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), foreach(), if(), SetPauseInFacility()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, for(), DrawRamp(), if(), foreach()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, Perpetuum.Services.EventServices.EventMessages, GetMessage(), EventMessageSimple()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), UpnpNatDeviceInfo(), Open.Nat.Upnp

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, foreach(), Build(), Create()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), for(), CollectEnvironmentFromPosition(), ZoneEnvironmentHandler()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, GetRandom(), Add(), Perpetuum.Collections

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Perpetuum.Network, Post()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), OnProcessReceivedRawData(), for(), Perpetuum.Network

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), Perpetuum.Items, CalculateValue()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty(), CalculateValue()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), if(), OnRepair(), OnAction()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader, GetByPresence()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, GetUnitInfo(), CombatLogHelper()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), Perpetuum.AdminTool.Views, OnAddItemClick()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), ItemTemplate(), OnValidate(), if()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Dispose(), Log(), BufferedLogger()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, MineralScanResultList, HandleRequest(), Perpetuum.RequestHandlers

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, GetAllByAccount(), Perpetuum.Accounting.Characters

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, using(), PerpetuumException(), HandleRequest()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobot(), SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), if()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), ISelector, Perpetuum.Selectors

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), TestOne(), Perpetuum.Services.MissionEngine, for()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), CharacterSettingsSet, Perpetuum.RequestHandlers.Characters

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, Perpetuum.AdminTool.Common, CreateInstanceCore()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, getWeatherState(), CreateUpdatePacket(), Perpetuum.Services.Weather, Update()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), Perpetuum.AdminTool.Data, catch()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): IState.cs, Exit(), Enter(), AnonymousState(), Update()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), if(), foreach(), OnRemoved()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmo(), MiningCycleTimeModifierProperty(), MiningAmmoModifier()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), if()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMultiQuery()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityInfo()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), TradeCancel(), Perpetuum.RequestHandlers.Trades

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, using(), foreach()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), EntityEnvironmentDescription, Perpetuum.Zones.Environments

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), ToDictionary(), GetCapacityInfo()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, HandleRequest(), SocialFriendRequest, switch(), Perpetuum.RequestHandlers.Socials

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, ILogEventFormatter, Format()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, Perpetuum.Groups.Alliances, ToDictionary()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), foreach(), if(), LookUpContainerForMissionDeliverItems()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, BuildCommand(), AccountTransactionLogger

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), BuildConstructionAmmoLoot(), if(), return()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), Perpetuum.Services.Social, ISocialService

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), Perpetuum.Services.Sessions, DeselectCharacter()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), Perpetuum.Zones.PBS, if(), OnAction()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, AddToDictionary(), Perpetuum.Zones.PBS, TransferToConnections()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), if(), ContainerHelper(), GetFromStructure()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Upsert(), Perpetuum.Services.EventServices

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), SendPackets(), Perpetuum.Zones

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), GetEnums, Perpetuum.RequestHandlers

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, foreach(), OnGathererMaterial(), using(), GenerateHeat()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDeselect()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), OnNext(), Perpetuum.Services.Daytime

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters(), if()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Extension(), Perpetuum.RequestHandlers.Extensions, using()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory(), HandleRequest()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), DoSummon(), SetStartCore(), if()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), return(), Node(), NormalRoamingPathFinder()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, _onSubscribe(), AnonymousObservable()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, TotalOut(), OnPropertyChanged(), OnIsLoadingChanged(), foreach()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Update(), if(), Perpetuum.Timers

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), PerpetuumException(), using()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), ToInactiveAI(), WriteLog(), AttackHostile()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), GetEpForNpc(), Perpetuum.Zones.NpcSystem

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), CreateAndAddFlock(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), catch(), SetStatus(), foreach()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), if(), GetProbability(), OnTargetScanned()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, DistortionMultiplier()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), if(), MineralExtractor(), for()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, ToString(), SpawnPortalMessage()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, ServerMessage, HandleRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), CombatDrone(), IsHostile(), if()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), if(), LoadChassisBonusesAsync(), Perpetuum.AdminTool.NewRobot

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments, ConvertTilesToList()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters(), HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), if(), TransferCredit(), foreach()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), Perpetuum.Services.TechTree, UpdatePoints(), GetAvailablePoints()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportToZoneObject

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportQueryWorldChannels

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), ISparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), NoxEffect, Perpetuum.Zones.Effects

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), LoadFromClone()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, Perpetuum.AdminTool.Entities, while(), if(), BuildRoots()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), PerpetuumException(), using()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocessQuery()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), HandleRequest_old()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), MailList, Perpetuum.RequestHandlers.Mails

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, if(), SetupEffect(), CreateAndConfigureRcu()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, Perpetuum.Units, PropertyOnPropertyChanged(), UnitOptionalProperty()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), catch(), Perpetuum.RequestHandlers, if()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), while(), NewItemRepository(), if()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), foreach(), AddChassisBonusAsync(), AddRobotTemplateMergeAsync()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, IFittingPresetRepository, DeleteById()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, DeleteById(), CreateRobotFittingPresetFromRecord(), Get(), GetAll()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), SendHighScoreToPlayer(), if(), CreateHighScoreFromRecord()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), GetNonPersistentArtifactIds()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), if(), return()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), if(), GetResearchLevel(), GetCalibrationDefault()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, GetResearchLevels(), HandleRequest()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, FreshNewsCount, HandleRequest()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, HandleRequest(), GetDistances, Perpetuum.RequestHandlers

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, DoNextRound(), NextRoundProduction()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), PerpetuumException(), GetRobotInfo()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), if(), OnError()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), RobotTemplate(), foreach()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), if(), return()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels, SendNewPlayerTutorialMessage()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), SaveLayer(), if()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), if(), SetAmmo()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), CheckDeploymentAndThrow(), MobileStrongholdTeleport()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), if(), Flush()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), OnStateChange(), EnvironmentalEffectHandler()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), using()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), if(), foreach()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), MineralScanResultBuilder(), for()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), ApplyEffectToTargets(), if()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), if(), PerpetuumException()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), AddEffectModifier(), HarvestingAmountModifierProperty()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), CalculateBarrier(), BarrierInfo()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), if(), IsInLineOfSight()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, Generate(), MissionStructureNameGenerator

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), ContainerFinder(), Visit()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), if(), RetreatIndustrialDroneAI()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, CorporationHandler(), ArgumentOutOfRangeException(), if()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, ExtensionResetCharacter(), PerpetuumException(), if()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), if(), return()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), StationaryIdleAI(), if()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), if(), ArtifactSpawnRate()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), Perpetuum.Items, AddError()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), Equals(), DateTimeRange()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), InDoubt(), Enlist()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), if(), RandomMission()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnPickAttributeClick(), OnRemoveStatClick()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), foreach(), if()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Start(), Perpetuum.Zones.Movements

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), ZoneMissionInProgress(), if()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), ZoneFixPBS, Perpetuum.RequestHandlers.Zone

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), if(), Perpetuum.RequestHandlers

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): Wallet.cs, OnBalanceUpdating(), if(), SetBalance()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), NpcStateAnnouncer(), WriteNPCStateAnnouncerLog()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), ShiftedConsumerTimer(), action()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), SteamListAccounts(), CreateNewSteamAccount()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), Perpetuum.Accounting, GetProductInfos()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), if(), foreach()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), NPCCheckCondition

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb(), SaveLog()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, ToDictionary(), Perpetuum.Groups.Corporations

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), WallBuilderModule(), ForceGrowWall()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), OnCompleted(), EnlistVolatile()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), Add(), QuadTree()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition(), GetSpawnPosition()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), foreach(), if()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), CollectProductionComponents(), Visit()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), if(), HomingAI()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, NullCoreRecharger, Perpetuum.Units

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), PackageItemPickItem(), foreach()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ModuleProperty(), ApplyEffectModifiers()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), UnitScanner(), Visit()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), foreach(), if()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), if(), SensorDampenerModule()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), if(), Equals()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, RoamingState(), foreach(), if()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), Deploy(), ItemDeployer()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), EscortIndustrialDroneAI(), if()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), ToDictionary(), DynamicCalibrationProgram()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), while(), ChassisBonusRow()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), catch(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), if()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), CreateMessageToClient(), using()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), CorporationSetInfo, Perpetuum.RequestHandlers.Corporations

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, ExcavatorModule(), SetupEffect()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), MobileWorldTeleport(), if()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), if(), ReloadAsync()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), Equals(), New()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), CorePumpHandler(), if()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), Clear(), if()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), GetTargetsByPosition(), OnEffectRemoved()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), Equals(), if()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Warning(), Log()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), foreach(), Perpetuum.Robots

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, Perpetuum.Services.Channels, PresetChannelRoles.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): LayerType.cs, Perpetuum.Zones.Terrains, LayerType.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): LockType.cs, Perpetuum.Zones.Locking, LockType.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2428 - "Entity (Community 2428)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2431 - "Entity (Community 2431)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, Perpetuum.Host.Requests, RequestHandlerFactory.cs

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 1.00
Nodes (3): SocialState.cs, SocialState.cs, Perpetuum.Services.Social

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2408 - "Entity (Community 2408)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, PortMapper.cs, Open.Nat

### Community 2405 - "Entity (Community 2405)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2413 - "Entity (Community 2413)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateField.cs, AggregateField.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

