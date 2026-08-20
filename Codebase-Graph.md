# Graph Report - src  (2026-08-20)

## Summary
- 20926 nodes · 35331 edges · 2761 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `UnpackItems` - 3 edges
2. `UnstackAmount` - 3 edges
3. `ListContainer` - 3 edges
4. `ChangeAmmo` - 3 edges
5. `IWeatherService` - 3 edges
6. `ILootItemRepository` - 3 edges
7. `EquipModule` - 3 edges
8. `RelocateItems` - 3 edges
9. `LootItemRepository` - 3 edges
10. `SetItemName` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZonePlaceWall(), ZoneLockLayers(), ZoneSetTilesTerraformProtect(), ZoneSetTilesSyndicate(), ZoneUpdateSlope(), ZoneCopyGroundType(), ZoneClearWalls() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, CanBeKilled(), Build(), CalculateValue(), foreach(), DoExplosion(), for() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, PrepareInfoDictionary(), Perpetuum.Services.MissionEngine.Missions, SetIssuerCorporationAndAllianceByConfigMission(), ResolveLocationsOnAllTargets(), SendZoneNewMission(), IncreaseStanding(), GetTargetsInOrderOfCompletion() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, SetAllExtensionLevel(), SetActiveRobot(), SendErrorMessage(), return(), ReloadContainerOnZone(), ReferenceEquals(), Perpetuum.Accounting.Characters (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, CreateCombatLogger(), ClearStrongholdDespawn(), CheckDockingConditionsAndThrow(), catch(), CalculateTokensDrop(), ApplyTeleportSicknessEffect(), FullArmorRepair() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, CheckPrimaryQuantityAndThrow(), CheckMineralAsPrimaryDefinition(), DrillMineralRandomTarget(), DealWithCPRGGenerators(), CopyZoneInfo(), TryScaleByTypeOrCopyPrimaryQuantity() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteValueToDb(), WriteRoleHistory(), SetColor(), SendInsuranceList(), LogTransaction(), ListPreviousAliases() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, lock(), IsInLootRange(), Build(), AddLoots(), SendPacketToLooters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, OnTargetComplete(), OnHandleMissionEvent(), LootZoneTarget(), if(), HarvestPlantZoneTarget(), HarvestPlantEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), switch(), ReadPositionArray(), ReadPosition(), ParseValueAsArray(), Perpetuum.GenXY (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, InsertPenaltyPoint(), InsertExtensionRemoveLog(), for(), ExtensionSubscriptionStart(), AccountTransactionLogEvent(), AccountManager() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleGetLayer(), HandleEnablePvp(), HandleGangDoodle(), HandleDeployItem(), foreach(), HandleControlCommand(), for() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, UseSwitchRandomTarget(), UseSwitchMissionTarget(), SpawnItemMissionTarget(), ScanUnitMissionTarget(), RandomPointMissionTarget(), PrototypeMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, if(), ICorporationManager, Update(), Stop(), TryGetInvite(), GetJoinEnd() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, RandomMissionTarget(), ProcessSecondaryQuantity(), ProcessQuantityOrSkip(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookUpPrimaryDefinitionOrSelectNpcDefinition(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), TryScaleByTypeOrCopyPrimaryQuantity() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, IsDockingAllowed(), IntrusionLogEvent, SetSiteMessage(), SetEffectBonus(), SetDefenseStandingLimit(), SelectNextIntrusionStartTime(), SAPInfo() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, CalculateCPRGForgeTimeSeconds(), EndCalibrationProgramForge(), CreateWithRandomEID(), DoResearchKitMerge(), PBSPrototyperFacility(), PBSRefineryFacility() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, GetProductionDescription(), GetFacilitiesByBaseEid(), GetFacilityByBaseAndType(), GetFacilitiesByEid(), ScaleComponentsAmount(), return(), ResearchItem() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, GetDamagedLootFromBase(), DropLootToZoneFromBase(), GetCapsuleDefinitionByPBSObject(), UpdateWeightToSql(), ValidateExpiringPBSDockingBasePlacement(), ValidatePBSDockingBasePlacement(), DegradeTowardsOriginal() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ScanUnit(), AdvanceTarget_ScanContainer(), AdvanceTarget_ScanMineral(), GetRewardFee(), Factory(), ForceComplete(), WriteSuccessInfo() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, PBSReinforceHandler(), OnUpdate(), OnUnitPropertyChanged(), Init(), IncreaseReinforceCounter(), if() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetAgent(), FilterRequiredExtensions(), FilterStartItems(), GetRequiredExtensions(), GetPossibleMineralDefinitions(), GetPeriodicMissionIds(), GetMissionIdsByAgent() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_drill_mineral() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, Perpetuum.Services.MarketEngine, IsVisible(), MarketTaxChangeLogger(), ToDictionary(), StoreTax(), Visit(), GetItemsCount() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, if(), GetOwnerRefundMultiplier(), GetTerritorialDictionary(), GetNetworkNodeRange(), Perpetuum.Zones.PBS.DockingBases, PBSDockingBase() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, RotateCCWWithTurns(), RotateAroundOrigo(), Rotate90CW(), GetPositionTowards2D(), GetHashCode(), GetEightNeighbours(), IsWithinOrEqualRange() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, Finish(), Enter(), Exit(), ActiveModule, ModuleState(), ITimedModuleState (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, CreateTargetsInProgress(), ComputeParticipantBonusMultiplier(), CollectComponentsForCPRG(), CollectIncompleteTargetsByType(), PerpetuumException(), MissionInProgress(), OnMissionFailure() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnEnterZone(), OnDamageTaken(), OnDeleteFromDb(), OnBroadcastPacket(), InitLockHander(), GetRobotComponentOrThrow(), Initialize() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, SessionConnection(), Send(), SendMessage(), Session(), using(), CreateRequest() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, AttachConnection(), foreach(), DebugInfo(), DeleteConnectionFromDb(), SetWeight(), ToDictionary() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetBoolean(), for(), FakeDataReader(), Dispose(), GetGuid(), GetFieldType() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, SendBitmapFinished(), HandleRequest(), return(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, CreateGroundTypeMap(), CreateElectroPlantMap(), CreateDecorBlockingMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, Scale(), ResolveLocation(), ResolveLinks(), PostLoadedAsConfigTarget(), ModifyWithRecord(), MissionTargetInProgressFactory(), MissionTarget() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, DeliverObjectiveReward(), DeliverLeaderboardReward(), DailyPool(), Translate(), SendIntroMail(), SendTierUnlockMail() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, GetPackageItems(), GetCurrentPoints(), GetLeaderboardRewards(), GetObjectives(), AddPoints(), AddLeaderboardReward(), AddObjective() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, Exists(), DockIn(), DockingBase(), IsOnGammaZone(), JoinChannel(), IsVisible() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimeMultiplier(), GetMaterialPoints(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage(), GetMaterialEfficiencyPercentage(), GetLinesByFacilityEid(), GetMaterialAmountMultiplier() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): Mill.cs, using(), RealMaxSlotsPerCharacter(), RemoveStorage(), TryNextRound(), GetMaterialExtensionBonus(), GetLinesList(), GetFacilityInfo() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnDamageTaken(), OnEnterZone(), OnEffectChanged(), AddAssistThreat(), AcceptVisitor(), AddPseudoThreat(), HasFriendsNeedingSupport() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, SetLevel(), SetDespawnTime(), SetConfig(), RiftNpcGroupInfo, RiftActivator, Rift() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InformAllPlayers(), if(), foreach(), DeploySAP(), CleanUpIntrusionProductionStack(), DegradeIntrusionProductionStack(), CheckIntrusionStartTimeAsync() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendDouble(), AppendBool(), AppendArea(), ReadLong(), PutLong(), ReadGuid(), ReadInt() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, DisableFacility(), Enter(), EnergyStateFactory(), SendMessageToProductionEngineOnConnection(), PostCoreSubtract(), RefreshInfo() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetTimeExtensionBonus(), GetStandingPoints(), GetSlotExtensionBonus(), GetStandingOfOwnerToCharacter(), GetFacilityPoint(), EndProduction(), GetFacilityBonus() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, Perpetuum.Services.MissionEngine.TransportAssignments, PerpetuumException(), RetrieveTransportAssignment(), GetRunningTransportAssignments(), GetMaxOwnedAssignments(), GetOrCreateTransportStorage(), GetCountInfo() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, LockHandler(), OnLockError(), IsLocked(), GetLockByPositionString(), GetLockByPosition(), GetLockByEid() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetLowestSellOrder(), GetHighestBuyOrder(), GetExpiredOrders(), Perpetuum.Services.MarketEngine, MarketOrderRepository(), NotImplementedException() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, SubmitItemMissionTarget(), SpawnItemMissionTarget(), ScanUnitMissionTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetRunsOnZone() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, ToDictionary(), return(), SendUpdateToAllPossibleMembers(), GetThis(), GetProximityBoard(), GetProximityCheckInterval(), GetNoticedUnits() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, WriteLocalChatLog(), while(), WriteFQLog(), HandleLogout(), HandleClientUpdate(), HandleClosingSocket(), LogoutRequest() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, WasProgress(), switch(), AdvanceBonusInGang(), AddToFinishedMissions(), MissionTargetAdvancedAsync(), MissionTargetAdvanceByType() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Create(), CanStartVote(), CastVote(), catch(), GetVotes(), Leave(), IsMember() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IPBSUsesCore, IPBSObject, IPBSReinforceHandler, SendNodeUpdate(), return(), SendNodeDead() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCorporation(), Get(), GetCacheKey(), GetSocial(), GetPlayerRobotFromZone(), GetPrivateCorporation(), WriteValueToDb() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RegisterCharacterToDocument(), OnDocumentTransfer(), Perpetuum.Groups.Corporations, OnCorporationLeave(), GetRegistered(), GetDocumentConfig() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnGangDisbanded(), OnConnectionAccepted(), OnGangCreate(), ToString(), SetGang(), Stop(), Start() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, Perpetuum.Groups.Corporations, IBulletinHandler, if(), InsertEntry(), BulletinDescription, foreach() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertDecimalArray(), ConvertDateTime(), ConvertDecimal(), ConvertPosition(), ConvertNumber(), ConvertPoint(), HasValue() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, GetAllChannels(), DeleteChannel(), DiscordPayload, DiscordPinnableMessage(), SetTopic(), SessionOnCharacterSelected(), SetMemberRole() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, StartPrototype(), ReturnReservedItems(), CreateWithRandomEID(), CancelProduction(), CalculatePrototypeTimeSeconds(), GetTimeExtensionBonus() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveChild(), Perpetuum.Containers, RebuildTree(), PerpetuumException(), SelectDamagedItems(), RemoveItemFromTree(), RemoveItemByDefinition() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, Perpetuum.Services.ProductionEngine, IProductionInProgressRepository, LoadReservedItems(), GetByCharacter(), Factory(), CreateProductionInProgressFromRecord(), cast() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, LoadParentEntity(), GetFullTree(), IsCategory(), GetOrLoadParentEntity(), EnlistTransaction(), AddChild(), ClearChildren() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, RawSqlChange(), OnStartTimeChanged(), OnStartTimeTextChanged(), Perpetuum.AdminTool.ViewModels, _onComplete(), Finish(), BuildSeasonScript() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, AddToZone(), BuildSAPInfoPacket(), AppendPlayerTopScoresToPacket(), GetCorporationScores(), GetPlayersWithScore(), GetPlayerInfo(), GetCorporationTopScores() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, AnnounceServerWide(), AnnouceRespawn(), AnnounceDisappearance(), OnSafeDespawn(), OnDeath(), OnDeAggro() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, if(), GetCalibrationProgramFromPool(), CopyZoneInfo(), GetDefinitionFromMissionItemsPool(), while(), TryCopyDefinitionFromPrimaryLinkedTarget(), TryCopyQuantityFromPrimaryLink() (+17 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, GetMissionCountData(), GetBonusMultiplierForMissionStart(), FindMissionInProgressByMissionGuid(), FindMissionInProgressByMissionId(), for(), TryCreateMission(), RunningMissionList() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfNullOrEmpty_rejects_null_and_empty(), ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfTrue_and_ThrowIfFalse_are_mirror_images(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfError_passes_NoError_through_and_throws_on_anything_else(), ThrowIfEqual_throws_on_equality_and_returns_the_value_otherwise() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, CanExport(), AddLeaderboardReward(), AddObjective(), AddTier(), SaveGeneral(), SeasonDetailViewModel(), QueueSaveLeaderboardReward() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, SaveHelpersToDb(), OnUpdate(), OnUpdateToDb(), Perpetuum.Zones.PBS, SetOnlineStatus(), SendNodeUpdate() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, FullMapScan(), Factory(), CorrectZone(), Stop(), SetSpeedLow(), SetSpeedHigh() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, Enter(), BuildPath(), EjectCargo(), RunModules(), IsLockValidTarget(), IsValidAttackPosition() (+16 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVoteEntries(), GetVote(), if(), GetVotesByGroup(), GetMyOpenVotes(), CastVote() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, GetTargetsByProgressUpdate(), GetArtifactTargets(), GetDefinitionAndQuantityInfo(), GetKioskMissionInfo(), TryGetLinkedTargetOrderForContainer(), while(), Update() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, VisitLock(), PerpetuumException(), using(), UpdateProperty(), switch(), GenerateHeat() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Update(), SetPrimaryDwellTime(), SelectPrimaryTarget(), TryMakeFreeLockSlotFor(), IsAttackable(), GetPrimaryOrMostHatedHostile(), InitSelector() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, GetModule(), EquipModuleOrThrow(), GetPropertyModifier(), GetOrThrow(), AcceptVisitor(), CheckUniqueModule(), CanChangeModule() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, GenerateMissionSpots(), FillEllipseOnPoint(), foreach(), for(), IsKeepDistance(), InitPoints() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, UnBan(), SetTopic(), PinnedAnnouncement(), SetPassword(), SetMemberRole(), JoinChannel() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, OnExit(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask(), NullRoamingState(), IsDeadAndExiting() (+15 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, catch(), foreach(), GetAllDefaultMarketsEids(), TryGetDockingBaseEidForMarketEid(), Perpetuum.Services.MarketEngine, InsertAveragePrice() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): Player.cs, switch(), SaveCombatLog(), SendError(), SetCombatState(), DockToBase(), ApplySelfTeleportEnablerEffect(), ApplySyndicateAreaEffect() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetInsuranceEndDates(), GetConditions(), GetCorporationInsurances(), GetInsurance(), foreach(), CleanUpInsurances(), CheckInsuranceOnDeath() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnInsertToDb(), OnEnterZone(), OnUpdate(), OnOnlineStatusChanged(), PostCoreSubtract(), OnWarmUpCycle(), PBSEffectNode() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, AddToRunningProductions(), AddFacilityToCache(), ProductionProcessor(), RemoveFacilityFromCache(), RemoveFromRunningProductions(), if(), ForceEndProduction() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, LOSCheckAndCreateBeam(), Initialize(), InitState(), LockChangedHandler(), switch(), Perpetuum.Modules, SendAmmoUpdatePacketToPlayer() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, MineralNode(), OnDecrease(), OnExpired(), MineralNodeEventHandler(), SetValue(), Perpetuum.Zones.Terrains.Materials.Minerals (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetFacilityInfo(), GetSlotExtensionBonus(), GetMaterialExtensionBonus(), GetCharacterNominalResearchTimeSecondsWithLevelDifference(), Perpetuum.Services.ProductionEngine.Facilities, MoveItemsToStorage(), GetTimeExtensionBonus() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TerrainUpdateMonitor(), UnsubscribeLayerUpdatedEvents(), TerrainUpdateInfo(), TileUpdateInfo(), switch(), OnTileUpdated() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, GetHangarStorage(), Create(), CorporateHangar, GetCorporation(), CollectHangarRentAsync(), CheckAccessAndThrowIfFailed(), catch() (+14 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): Item.cs, PropertyModifierCollectionFactory(), Item, OnPropertyChanged(), Perpetuum.Items, BuildPropertiesDictionary(), AcceptVisitor(), AddProperty() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, CoreStateBase(), CreateWarmUpEnergyState(), Exit(), CreateActiveEnergyState(), WarmUpRawCoreState(), WarmUpCoreUserNodeState(), Init() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddEquipmentSetsMergeAsync(), AddActivityRatesAsync(), AddEquipmentSetMembersAsync(), var(), return(), Perpetuum.AdminTool.Export (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, MissionExpireCycle(), RemoveCollector(), SetMissionBonus(), SpawnStartItemsForConfigMissions(), AddMissionInProgress(), AddNewMissionInProgress(), AdministrateNewMission() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, AddToDictionary(), PBSObjectHelper(), OnUnitDamageTaken(), OnSave(), OnUpdate(), lock(), IsConstructionUp() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, Perpetuum.Accounting, UnlockEpAndReset(), InsertPenaltyPoint(), IAccountManager, GetWallet(), InsertExtensionRemoveLog() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetConstructionRadius(), AddEffectsDebugInfo(), GetBlockingRadiusOrDefault(), AddThreat(), IsPlayer(), IsPlaceableOutsideOfDockingbaseRange(), GetTransmitRadius() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_drill_mineral(), Perpetuum.Services.MissionEngine.MissionTargets, PerpetuumException(), Visit_MissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, OpenSettings(), OnCurrentModeChanged(), Logout(), MainViewModel(), InitializeLookupsAsync(), Perpetuum.AdminTool.ViewModels, PackageRepository() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, while(), BuildLayerUpdatePacket(), areaAction(), action(), UpdateNatureCube(), PutPlant(), Perpetuum.Zones.Terrains (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitGeoscanDocuments(), GetPeriodicMissions(), InitArtifactInfos(), if(), ChechBranchingMissionTargets(), foreach(), CollectRandomMissionsByLocation() (+13 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, Update(), ToGuardCombatDroneAI(), ToEscortCombatDroneAI(), ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), return(), ReturnToHomePosition() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, FindMissionOwnerByGuid(), Exception(), catch(), FindIndustrialMissionGuidWithConditions(), ReadMissionInProgressByGuid(), MissionAdvanceDockInTarget(), MissionHelper (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, CashInOnSubmit(), InsertToDb(), GiveToVolunteer(), Expired(), GiveUpAssignment(), GetContainer(), ToPrivateDictionary() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, InitLockHander(), IsInLockingRange(), Perpetuum.Robots, IsLocked(), GetPrimaryLock(), GetLockPackets() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, SendNodeUpdate(), OnUpdateToDb(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets, OnDead(), LockHostile(), HandlePBSEvent() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, SendMemberOnlineStateToAll(), RemoveMember(), SendAddMemberToAll(), SendJoinedToMember(), ToDictionary(), SetTopic(), SetId() (+12 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, GetAllMappingsAsync(), CreatePortMapAsync(), DeletePortMapAsync(), catch(), Open.Nat.Upnp, GetSpecificMappingAsync() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Unpack(), UnpackMany(), using(), SendErrorMessageToOwner(), PackMany(), Perpetuum.Items (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, using(), PushPlayersFromPosition(), return(), LogDockingBaseLoot(), DropLootToZoneFromBaseItems(), CheckZoneForDeployment(), DoTerraformProtectionForEgg() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, OnGathererMaterial(), OnAction(), if(), HarvesterModule(), GenerateHeat(), using() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, return(), OnUpdate(), Perpetuum.Zones.PBS.HighwayNode, PBSActiveObjectAction(), OnEnterZone(), OnConnectionCreated(), OnDead() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, ReleaseRemoteChannel(), while(), UseRemoteChannel(), Update(), HasFreeBandwidthFor(), Perpetuum.Zones.RemoteControl (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): Mission.cs, ToDictionary(), MatchStandingToLevel(), Perpetuum.Services.MissionEngine.Missions, RandomMission(), Init(), GetMissionAverageSeconds(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckPvpState(), DoChange(), EquipChange(), GetContainer(), CheckFieldTerminalRange(), CheckContainer() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BDecryptTicket(), ISteamManager, Perpetuum.Services.Steam, HasSteamApp(), if(), UnixTimeStampToDateTime() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, IsCloserThan(), GrowPlantOnTile(), GetPlantTypeCountFromRange(), Perpetuum.Zones.Terrains, CubeAction(), Commit(), Clone() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, GetMembers(), Gang(), GetGangData(), Factory(), IsMember(), GetOnlineMembers() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, if(), foreach(), FieldContainer(), HasAccess(), CanRemoveIfEmpty() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, Init(), GetMaxReactorPlasmaPrice(), GetMarketOrdersInfo(), if(), foreach(), CreatePlasmaBuyOrdersOnExistingGammaBases() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), while(), SendToCharacters(), SendToAccount(), SendToCharacter(), SendToAll() (+11 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, if(), Equals(), GetHealthRatio(), HealPlant(), PlantInfo, IsPlantOnMaximumState() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddToDictionary(), AddDirectPresenceToPosition(), DropLootFromSecondaryDefinition(), AttachToNpc(), CanHandleMissionEvent(), GetAttachedDisplayOrderForContainer(), SendReportToMissionEngine() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, while(), VarName(), AddDefinitionConfigAsync(), AddAggregateValuesAsync(), AddComponentsAsync(), AddBeamAssignmentAsync() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, SendMessage(), OnPlayerExitZone(), SendEntryMessage(), Perpetuum.Services.Strongholds, using(), StrongholdPlayerStateManager() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, HasMineral(), GetNearestNode(), GetNode(), GetNodesWithinRange(), for(), OnNodeDecrease(), LoadMineralNodes() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), PickCalibrationCategory_Click(), PickAttributeHead_Click(), PickCalibrationAttribute_Click(), PickAttributeMain_Click(), Perpetuum.AdminTool.Views (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithException(), ToClient(), ToOnlineCharacters(), WithEmpty(), Perpetuum, extraInfoBuilder(), FromRequest() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithSapDefinition(), WithWinnerCorp(), AddParticipant(), AddParticipants(), IsSystemGenerated() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, AppendAllLines(), WriteAllLines(), ReadAllText(), WriteAllBytes(), ToString(), ReadAllBytes() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Update(), ToEscortIndustrialDroneAI(), ToHomeAI(), ToGatheringIndustrialDroneAI(), RunModules(), if() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository, GetAll(), GetByDefinition(), DeleteAll(), Delete() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): Npc.cs, HandleNpcDead(), foreach(), GetTagger(), GetDebugInfo(), AcceptVisitor(), using(), UpdateUnitVisibility() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Cancel(), ApplyDespawnEffect(), UnitDespawnerCanApplyEffect(), UnitDespawnStrategy(), Update(), UnitDespawnHelper() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, InitializeAsync(), BuildSummary(), CanSave(), Cancel(), BuildPartItems(), OnCloneChassisChanged(), nameof() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, foreach(), GetId(), AddConfigs(), UpdatePresence(), Update(), IInterzoneGroup (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, BuildTopicFromState(), Abbreviate(), BuildChatAnnouncement(), WriteNPCStateAnnouncerLog(), switch(), UpdateState() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, LinearInterpolate(), LimitWithFalloff(), CosineInterpolate(), ToInt(), while(), unchecked(), ToByte() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Perpetuum.Services.MissionEngine.MissionBonusObjects, SaveToDb(), MissionBonus(), return(), if(), GetBonusTimeMultiplier() (+10 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope(), VisitLevelTerraformingOperation(), tileAction(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), SyncRemoteChannels(), UseRemoteChannel(), RemoteControllerModule(), OnAction(), Perpetuum.Modules (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, Perpetuum.RequestHandlers, LogActivation(), LogRandomItemCreated(), LogOpen(), HandleSparkTeleportDevice(), HandleRequest() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, OnFilterTextChanged(), foreach(), ExportEntityAsync(), EntitiesViewModel(), MatchesFilter(), OpenNewRobotDialogAsync(), OnSelectedCategoryNodeChanged() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadStorageEid(), LoadFacilityEidsFromActiveZones(), LoadAllLiveFacilityEids(), InsertProductionComponentsForRobotComponent(), InsertComponentToSql(), DeleteComponentFromSql(), GetComponentAmountFromSql() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, CreateLootItemFromRecord(), Add(), DeleteAll(), Delete(), Update() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), ToHomeAI(), HasScreeningFriendly(), for(), FindSupportPosition(), HasLineOfSight(), SnapshotFriendlyPositions() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): Container.cs, if(), GetItem(), foreach(), GetItems(), return(), RelocateItem(), RelocateItems() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, PostCoreSubtract(), OnWarmUpCycle(), OnActiveCycle(), OnUpdate(), if(), ToWarmUpState(), WriteLog() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, SelectRewards(), MissionRewardItemSelector(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChangeCalculator(), CollectStandingChanges(), Init() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): Market.cs, Market(), if(), IsPlayerControlledMarketTax(), InsertVendorSellOrder(), using(), PayOutToSeller(), MarketTaxHelper() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, CompareTo(), AStarFinder(), Backtrace(), AStarLimited(), Perpetuum.PathFinders, if() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, foreach(), catch(), QueryPrices(), GetRepairRatio(), if(), Perpetuum.Services.ProductionEngine.Facilities (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Load(), GetName(), IEntityRepository, Insert(), Update(), LoadRawTree() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, BaseTypeRequiredAttribute(), AspMvcActionAttribute(), AspMvcAreaAttribute(), AspMvcControllerAttribute(), MeansImplicitUseAttribute(), HtmlAttributeValueAttribute() (+9 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, Perpetuum.Zones.RemoteControl, SentryTurret(), UpdateUnitVisibility(), OnUpdate(), IsFriendly(), AcceptVisitor() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, if(), GetActiveReinforcments(), GetNextWave(), GetHomePos(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, FindSpawnPosition() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetRandomName(), SetItemName(), Perpetuum.Containers, PerpetuumException(), SetAllowDelete(), AddItem(), AcceptVisitor() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_fetch_item(), Init() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableSpots(), FromRecord(), CreateFromSpot(), CountSelectableByType(), SetSelectableSpotAmount(), Perpetuum.Services.MissionEngine, Save() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnUpdate(), OnFlockRemoved(), OnFlockAllMembersDead(), OnPresenceExpired(), ClearFlocks(), if() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, GetTargetUnits(), Exit(), Enter(), EmitState(), CollectCoreConsumption(), Update() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, GrowPlants(), if(), ForEachInCube(), for(), ValidateTile(), ValidatePlants(), CleanPlantOnTile() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetDamaged(), LootItem(), LootItemBuilder(), Create(), AsRepackaged() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IndustrialDrone(), EjectCargo(), foreach(), if(), Save(), Perpetuum.Zones.RemoteControl (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, OnCreate(), GetRegisteredMembers(), IsRegistered(), GetRegisteredDictionary(), UpdateOwnerToSql(), UpdateValidUntil(), WriteBody() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, GetXmlElementText(), CancelAfter(), ContainsIgnoreCase(), Delay(), WhenAny(), ReadAsMany(), return() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, ReadAllLines(), WriteAllBytes(), ReadAllText(), ReadAllBytes(), CreateDirectory(), AppendAllText() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, IntrusionLootInfo(), Init(), if(), GetNpcLootInfos(), GetIntrusionLootInfos(), LootGeneratorItemInfo() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), GenerateHeat(), Extract(), DrillMineralEventInfo(), OnAction(), using(), Perpetuum.Modules (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), ToDictionary(), Perpetuum.Services.MarketEngine, MarketOrder(), IsModifyTimeValid(), PayBackBuyOrder() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Update(), Start(), RunningMissionList(), SendRunningMissionList(), ServerAddsParticipant(), SendRunningMissionListAsync() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, if(), foreach(), for(), GetNextRelicType(), ZoneRelicManager(), Update() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), switch(), ToString(), ToDictionary(), GetSpawnPosition(), foreach(), GetBehavior() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Equals(), CleanValidSessions(), DoUpdate(), SessionlessPlayerTimeout(), ReferenceEquals(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawStringTopLeft(), DrawNpcPresencesOnGraphic(), DrawPassableInGreen(), DrawPixels(), RegisterCreator(), foreach(), GenerateNewFlagsMap() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextString(), Perpetuum, NextLong(), NextTimeSpan(), NextByte(), NextDouble() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, using(), OnGathererMaterial(), Perpetuum.Modules, LargeDrillerModule(), GenerateHeat(), for() (+8 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod(), HandleRequest(), foreach(), for(), GetSlopeFromBuffer(), ZoneTerraformTest (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), AcceptVisitor(), if(), CheckDeploymentAndThrow(), ApplyTeleportCooldownEffect(), GetTeleportDescriptions() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, LoadFlocks(), OnFlockAdded(), if(), OnFlockAllMembersDead(), Update(), for() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, if(), GetNextWave(), GetHomePos(), GetActiveReinforcments(), FindSpawnPosition(), CleanupAllAttackers() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, while(), Set(), SetAll(), return(), SetMany(), Any() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AddProperty(), AcceptVisitor(), if(), ConsumeAmmo(), BlobEmissionProperty(), BlobEmissionRadiusProperty() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, Perpetuum.AdminTool.Seasons, BuildUpdateLeaderboardReward(), BuildUpdateObjective(), BuildUpdate(), BuildUpdateTier(), BuildDeactivate(), BuildActivate() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), Subscribe(), SetCurrentWeather(), SendWeatherUpdate(), Update(), OnSubscribe() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, RunTestParallel(), InsertChunk(), Perpetuum.Services.MissionEngine, LoadTerminalPositions(), MissionResolveTester(), if() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Perpetuum.EntityFramework, Init(), LoadAll(), LoadDefinitionConfigs(), GetByEid(), foreach() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnRowPropertyChanged(), OnFilterTextChanged(), TryAddNew(), SuggestNextPresenceId(), RemoveSelected() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Update(), Perpetuum.Services.Relics, Start(), Stop(), RollNextSpawnTime(), IsValidPos(), GetRelicCount() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnDiscardClick(), OnNewClick(), InitializeComponent(), OnDeleteClick(), Perpetuum.AdminTool.Views, OnSaveClick() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Factory(), Perpetuum.Zones.Effects, EnableModifiers(), WithCorporationEid(), SetType(), WithCorePerTick(), SetSource() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), FieldStealthEffectGenerator(), foreach(), CheckDeploymentAndThrow(), Perpetuum.Zones.FieldEffectGenerators, if() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCostFromDescriptions(), GetCostFromSparkTeleports(), GetMaxSparkTeleportCount(), GetSparkTeleportDescriptionInfos(), CreateSparkTeleport(), SparkTeleportHelper() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), OnSelectedRowChanged(), OnIsLoadingChanged(), ValidateGenxy(), RobotTemplatesViewModel(), Save() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, The_driver_really_does_reject_the_installer_string(), Keywords_that_still_carry_meaning_are_reported_too(), Perpetuum.Tests.Unit, Keyword_matching_ignores_case(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_keyword_no_list_could_have_predicted_is_reported() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): Gate.cs, Save(), PerpetuumException(), Perpetuum.Zones.Gates, Rename(), GetUnitsWithinRange2D(), GetDebugInfo(), AcceptVisitor() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, AllowAscii(), RemoveSpecialCharacters(), IsNickAllowedForPlayers(), RemoveComment(), Perpetuum, return() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetLifeSpan(), AbstractRelic, BuildAndAddToZone(), ToDebugDictionary(), OnUpdate(), Perpetuum.Services.Relics, RemoveFromZone() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Update(), Stop(), RemovePBSBase(), return(), Start() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), if(), EntityRepository(), Delete(), BuildTreeFromList(), Perpetuum.AdminTool.Entities (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, UnlockedSpark(), DeactivateSpark(), ConvertCharacterWizardSparkIdToSpark(), ActivateSpark(), switch(), Perpetuum.Services.Sparks, ResetSparks() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, AddDefaultUnit(), ZoneUnitServiceFactory(), IZoneUnitService, AddUserUnit(), GetAll(), if() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), Perpetuum.AdminTool.ViewModels, RecalculateNowAsync(), QueueSave(), ReloadAsync(), catch() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTodaysDailyObjectivesAsync(), LoadParticipantCountAsync(), LoadTiersAsync(), LoadTierDistributionAsync(), LoadAllSeasonsAsync(), LoadActiveLast7DaysAsync(), LoadActivityRatesAsync() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendInt(), AppendByte(), Reset(), Perpetuum.Zones, Packet(), PutInt() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, GetNpcDef(), foreach(), for(), GetNpcName(), Abbreviate(), BuildChatAnnouncement(), UpdateState() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), exceptionFactory(), Guard(), Perpetuum, ThrowIfZero(), ThrowIfNullOrEmpty() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteString(), WriteInteger(), WriteLong(), WritePosition(), WriteEscapedString(), WriteArray(), writeAction() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), ProcessNewEffects(), ProcessExpiredEffects(), RemoveEffectByToken(), GetEffectsByType(), GetEffectByToken(), EffectPropertyUpdateHelper (+7 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, LoadRedeemableItemById(), GetGoodiePacks(), GetNonRedeemedCampaignIds(), GetMyRedeemableItems(), ListGoodiePacks(), GetAll(), Activate() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, IsKeepOutMaterial(), Generate(), FindStartPosition(), GenerateNoise(), IsInRangeOfBaseOrTeleports(), switch(), KeepOutDist() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnDataContextChanged(), InitializeComponent(), OnAddKeyClick(), OnAddLanguageClick(), foreach(), TranslationsView(), while() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), SelectScreenFriendly(), Point(), ToAggressorAI(), ToHomeAI(), Enter(), IsValidCoverPosition() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, CreateBeam(), BlurTerraformingOperation(), ConsumeAmmo(), GetTerraformingOperation(), if(), switch() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IEscalatingFlocksReader, IEscalatingPresenceFlockSelector, Init(), EscalatingFlocksReader (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, SerializeSlots(), Perpetuum.AdminTool.ViewModels, OnLegDefinitionChanged(), ReadModules(), RobotTemplateEditorViewModel(), while(), TrySerialize() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, AcceptVisitor(), foreach(), for(), GravelLayer(), GetAll(), GravelConfiguration() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, ExecuteScalar_returns_the_first_column_of_the_first_row(), DbQueryTests(), Execute_on_no_rows_returns_an_empty_list(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), Execute_returns_one_record_per_row(), Perpetuum.Tests.Unit (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, AddMany(), TryGetStanding(), Remove(), StandingInfo(), ToDictionary(), ReloadStandingForCharacter(), GetReputationFor() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, ToDictionary(), SendInfoToCharacter(), UseItem(), OnRemovedFromZone(), GetPublicContainer(), GenerateName() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, switch(), using(), IsOnline(), catch(), Contains(), Get(), foreach() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToDictionary(), Perpetuum.EntityFramework, if(), ToString(), TryGet(), CalculateVolume() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): Area.cs, Position(), ToString(), ForEachXY(), ContainsInInnerCircle(), AddBorder(), GetOffset(), GetRandomPosition() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ResolveTemplateName(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), ResolveEntityName(), OnRowPropertyChanged(), MatchesFilter() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, OnZoneEffectRemoved(), RemoveEffect(), ZoneEffectHandler(), OnEnterZone(), GetEffects() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetPublicContainer(), GetMarket(), GetPublicCorporationHangarStorage(), GetProductionFacilities(), GetStationService(), GetDockingBase(), foreach() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, WarmUpEnergyState(), SaveToDb(), OnEffectRemoved(), Init(), OnApplyEffect(), OnEffectChanged(), if() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), using(), SeasonRepository(), LeaderboardEntryRow(), for(), INSERT(), return() (+6 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, SetPosition(), RelicInfo(), ToDictionary(), Perpetuum.Services.Relics, GetLevel(), GetFaction() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), StandingRepository, InsertStandingLog(), GetAll(), GetStandingForCharacter(), GetStandingLogs() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), SetLandingSpot(), SetActive(), SetId(), SetDescription(), SelectTypeByZones() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), RelicSpawnInfoReader(), GetPosition(), CreateRelicSpawnInfoFromRecord(), GetAll(), Position() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): Egg.cs, Perpetuum.Zones.Eggs, ClearSummoners(), Egg(), OnUpdate(), EndProgressBar(), AcceptVisitor(), Validate() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), RenameSet(), RemoveMember(), Perpetuum.AdminTool.ViewModels, LoadSetDetailAsync(), OnSelectedSetChanged(), OnThresholdPropertyChanged() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SetDecor(), InsertDecorSql(), Perpetuum.Zones.Decors, SampleDecorEnvironment(), IDecorHandler, DeleteDecorSql() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonInfo(), SeasonCreate(), SeasonForceEnd(), SeasonDeactivate(), SeasonAddTier(), SeasonStatus(), var() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, ReloadAsync(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnFilterTextChanged(), MatchesFilter(), catch() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, GetAll(), DeleteAll(), Get(), DeleteById(), Factory(), Perpetuum.Zones.Scanning.Results (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, RemoveMember(), SetRole(), PerpetuumException(), CreateGang(), ChangeLeader(), OnGangMemberRemoved() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Init(), SpawnFlock(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, foreach(), CreateWaveState() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnPresenceExpired(), IGrowingPresence, LoadFlocks(), InitStateMachine(), if(), foreach() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), RegisterDebugHandler(), PathFinderDebugHandler(), Perpetuum.PathFinders, PathFinderNodePassableHandler(), PathFinderNode() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, IsMember(), ChannelMember(), ChannelMemberRepository (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, using(), WriteCommandsToFile(), WaitForStop(), TerrainFactory(), PerpetuumBootstrapper, switch(), SteamManager() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, GetOrThrow(), DefaultAlliance, Create(), GetByCorporation(), GetCharacterMembers(), LoadCorporationsFromDb() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, AddProperty(), Initialize(), GetCleanDamages(), GetExplosionRadius(), if(), GetPropertyModifier() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), if(), IsFreelancerCorporation(), return(), Perpetuum.Groups.Corporations, AddMember() (+6 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, switch(), ProcessOverheat(), Perpetuum.Robots, RemoveAllOverheatEffects(), OverheatHandler(), ItemPropertyModifier() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): Area.cs, Slice(), Union(), SqrDistance(), Intersect(), FromRadius(), Distance(), Contains() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, CreatePacket(), Dispose(), Perpetuum.Network, IsConnected(), OnDisconnected(), OnProcessOutputRawData(), OnProcessOutputPacketData() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SaveAsync(), SeedTranslations(), Perpetuum.AdminTool.ViewModels, InitializeAsync(), NewItemDialogViewModel(), OnCloneSourceChanged(), nameof() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, if(), foreach(), AddThreat(), CallingForHelp(), AddBodyPullThreat(), RecalculateOptimalCombatRange(), RecalculateMaxCombatRange() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, if(), EconomyMarketHealthRepository(), var(), while(), return(), LoadMarketDataAsync() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadCorporationInfo(), IsAllianceDefault(), GetPureCorpsByAlliance(), LoadAllianceRaces(), LoadAll(), GetPureCorporationFromAllianceByPostFix() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, NullMineralNodeRepository, MineralNodeRepository(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), GetAll() (+5 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, return(), Perpetuum.Services.Mail, WriteToOutbox(), WriteMailToTargets(), ListFolder(), NewMassMailCount() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, UpdateOrDeleteItem(), UpdateProgess(), while(), SubmitItem(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), GenerateSpecimenProcessingItemList() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ScaleComponents(), Factory(), GetRequiredComponentsInfo(), GetPrototypeDefinition(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, UpdateUsedComponents() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, switch(), LoadTradeListAsync(), LoadPricingTraceAsync(), Perpetuum.AdminTool.AutoMarket, RefreshNowAsync(), LoadNicFlowAsync(), LoadDerivedMaterialsAsync() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, LockOrUnlockZoneLayers(), foreach(), CheckZoneId(), HandleLocalRequest(), if(), using(), SwitchZoneDegrade() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, A_connection_that_never_received_anything_reports_no_longest_gap(), The_longest_gap_survives_shorter_gaps_that_follow_it(), The_longest_gap_is_the_widest_interval_between_two_receives(), The_gap_still_in_progress_does_not_count_towards_the_longest(), ConnectionActivityTests, Receiving_data_resets_the_silence() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, SendToAll(), Shutdown(), StartShutdown(), SendStateToAll(), StopShutDown() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, LoadAsync(), BuildEnglishNameMap(), DeletePackage(), AddItem(), SaveNewPackage(), RemoveItem(), PackagesViewModel() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RefreshAsync(), RemoveBasketItem(), Perpetuum.AdminTool.ViewModels, if(), EconomyMarketHealthViewModel(), OnIsLoadingChanged() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverDeviceAsync(), DiscoverAsync(), Open.Nat, NatDeviceNotFoundException(), foreach(), NatDiscoverer (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, while(), Receive(), Open.Nat.Discovery, foreach(), RaiseDeviceFound(), if() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), InsertDecorSql(), DrawDecorEnvironment(), foreach(), Perpetuum.Zones.Decors, Initialize() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, AllianceNameOrNickTaken(), Perpetuum.Groups.Alliances, return(), IsAnyRole(), switch(), GetAllRoles() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, IsWalkable(), if(), IsWalkableForNpc(), GetZ(), SaveLayers() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule(), OnStateChanged(), OnApplyingEffect(), Perpetuum.Modules.RemoteControl, OnAction(), if() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess(), CollectMissionSpots(), ArgumentOutOfRangeException(), Start(), foreach(), Factory() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, DequeueNewUpdates(), UpdateGrid(), UpdateHolderCell(), Update(), TerrainUpdateNotifier(), foreach() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, UpdateProperty(), switch(), AddProperty(), AddEffectModifier(), Perpetuum.Zones.Scanning.Modules, GeoScannerModule() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), DoTeleport(), CharacterWizardInfo(), CreateRewardItems(), switch(), if() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, SaveAll(), ReloadAsync(), PresencesViewModel(), ResolveSpawnName(), RemoveSelected(), OnSelectedRowChanged(), MatchesFilter() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), NofRunningMissions(), MissionInProgressCollector, RemoveMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, GetMissionsInProgress() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, GetCategoryFlagsMask(), foreach(), CategoryFlagsExtensions(), IsUniqueCategoryFlags(), IsAny(), GetCategoryFlagsTree() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), OnInsertToDb(), ToDictionary(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetTargetFromConfig(), IsBetterThanOther() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Perpetuum.Services.Relics, GetRelicInfo(), IRelic, IsAlive(), Init(), SetLoots() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, NpcSpawnEventHandler(), GetHomePos(), foreach(), GetNextWave(), HandleMessage(), CheckMessage() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Observable, OnNext(), OnError(), OnCompleted(), if(), Create() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Update(), LoadRawTree(), Insert(), GetName(), LoadByOwner(), GetFirstLevelChildrenByOwner(), GetChildrenCount() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, Perpetuum.Zones, foreach(), CreateSingleBeamToPositions(), if(), for(), CreateBeams() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Perpetuum.Tests.Fakes.Data, Prepare(), RemoveAt(), IndexOf(), ExecuteReader(), CreateParameter() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, if(), InRange(), Perpetuum.RequestHandlers.Zone.Containers, while(), GetFieldTerminal(), CheckContainerType() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): Position.cs, GetUlongHashCode(), DirectionTo(), GetRandomPositionInRange2D(), for(), Equals(), while(), Point() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, CreateLocalRequest(), ForceQuit(), FakeSession(), DeselectCharacter(), Start(), SignOut() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Update(), Stop(), while(), Start(), ProcessLayerActions(), lock() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, Perpetuum.Zones, ILayerFileIO, IsTerrainConditionsMatchInRange(), IsValidPosition(), FindWalkableArea(), DoAoeDamageAsync(), CheckLinearPath() (+5 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, IsValidSpawnPosition(), NextWaveReady(), FindSpawnPosition(), foreach(), IsLocalRadiusClearForBase(), SetSpawnDelay(), SpawnNextWave() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Perpetuum.Zones, EnqueuePlayer(), GetQueueInfoDictionary(), Factory(), foreach(), Update(), QueueItem (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ToString(), NotImplementedException(), SapAttackers(), HasActivePresence(), for() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, IZoneSession, CancelLogout(), Perpetuum.Zones, ResetLogoutTimer(), EnqueueLayerUpdates(), SendTerrainData() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRelatedTemplate(), GetRandomDummyDecoyOthers(), GetRandomByMissionLevelAndRaceID(), FilterByRaceID(), GetRandomIndustrialNpc(), FilterByMissionLevel() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), using(), SendWelcomeMailBeginTutorial(), SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail, ListMails(), ListUsedFolders() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), ToString(), Perpetuum.Services.RiftSystem, GetDestination(), foreach(), IsExcluded(), GetExclusionCategories() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, if(), HandleRequest(), using(), RelocateItems, catch() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, Perpetuum.Zones, UpdateUnitRelations(), IsUnitWithCategoryInRange(), IsOverlappingWithCategory(), GetUnitsWithinRange2D(), GetUnitOrThrow(), GetStaticUnits() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Update(), FeedbackTypeSelector, Perpetuum.Zones.Terrains.Terraforming, switch(), Point(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, OnLoadFromDb(), CorporateHangarFolder, CreateCorporateHangarFolder(), if(), AddItem(), ReloadItems() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetSpecificMappingAsync(), if(), GetExternalIPAsync(), Open.Nat, GetAllMappingsAsync(), for(), UnregisterMapping() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, IGangManager, CreateGang(), GetGangByMember(), GetGang(), DisbandGang(), Perpetuum.Groups.Gangs (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), Stop(), SendPacket(), SendTerrainData(), SendBeam(), EnqueueLayerUpdates() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, Perpetuum, return(), ToVector2(), while(), IsInRange(), FloodFill(), GetNearestPoint() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, RefreshAsync(), Perpetuum.Services.Insurance, if(), catch(), InsurancePriceRefreshService, Refresh() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, DebugDictionary(), InsertToDb(), Equals(), DeleteFromDb(), GetDisplayType(), GetAsUnit(), ToDictionary() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Stop(), EconomySnapshotService, if(), Init(), Perpetuum.Services.Economy, Start() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, NetworkMapVisibility(), DockingBaseMapVisibility(), if(), Init(), AddToDictionary(), PBSTerritorialVisibilityHelper() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToDictionary(), Update(), ToString(), Perpetuum.Zones.NpcSystem.Presences, FlockFactory(), LoadFlocks(), CreateFlock() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): Damage.cs, Build(), CalculateDamages(), CalculatePlantDamages(), DamageBuilder, foreach(), DamageInfo(), Damage() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, Perpetuum.Containers, ToDictionary(), PerpetuumException(), PublicCorporationHangarStorage(), if(), AcceptVisitor() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, OnEnterZone(), CreateWarmUpEnergyState(), IsContributing(), GetLevelIncrease(), GetDebugInfo(), ToDictionary(), TryCollectCoreConsumption() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Pop(), DirectClear(), Perpetuum.StateMachines, if(), OnStateChanged(), StackFSM (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetMaterialExtensionBonus(), GetAdditiveComponent(), Perpetuum.Services.ProductionEngine.Facilities, GetFacilityInfo(), GetMaterialMultiplier(), RefineQuery() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnReloadClick(), OnAddClick(), InitializeComponent(), if(), OnRemoveClick(), Perpetuum.AdminTool.Views (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, if(), CollectMyMissions(), GetConfigMissionsByCategoryAndLevel(), FromRecord(), foreach(), Perpetuum.Services.MissionEngine.Missions (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, MineralConfigurationReader, if(), IMineralConfigurationReader, IMineralConfiguration, MineralConfiguration, return() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Visit(), InfoBuilder(), Perpetuum.RequestHandlers, if(), HandleRequest(), catch() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, IsMedicineLeft(), HealWallsInRadius(), GetWallHealerRadius(), GetWallHealerCycleTime(), Initialize(), OnUpdate(), WallHealer (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByName(), GetAll(), GetByEid(), GetByCategoryFlags(), Get(), Perpetuum.EntityFramework (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, if(), OnApplyingEffect(), AcceptVisitor(), ApplyEffect(), CanApplyEffect(), SetupEffect() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, if(), Perpetuum.RequestHandlers.Zone.Containers, UnequipAmmo, using(), HandleRequest(), CheckCombatState() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTop10Async(), LoadTop10CorpAsync(), LoadAsync(), LoadSnapshotsAsync(), LoadIdleNicAsync(), while() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, return(), if(), Perpetuum.Units, AppendToPacket(), OnArmorChanged(), HasFlag() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToAccount(), IMessageSender, Perpetuum, SendByCorporationRole(), ICorporationMessageSender, SendToCharacters() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo, if(), HandleRequest(), using(), CheckCombatState() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, Map(), InitContainer(), InitGame(), InitRelayManager(), if(), Stop(), return() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, OnUpdate(), IsHostilePlayer(), OnAggression(), OnUnitLockStateChanged(), IsHostileFor(), UpdateUnitVisibility(), UpdateVisibility() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Perpetuum.Network, Connect(), EnqueueCompletionSource(), OnReceived(), if(), SendHandshake() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, OnUnitsFound(), IsAllProbesVisible(), OnDeviceDead(), GetRegisteredCharacters(), GetProbeInfo(), if(), SendDeviceDead() (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), ToDebugString(), IndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, if(), Contains() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetPrerequiredExtensionsOf(), GetRequiredExtensions(), Perpetuum.Services.ExtensionService, GetExtensionPrerequireTree(), GetExtensionIDsByName(), GetExtensionIDByName(), GetExtensionName() (+4 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, PerpetuumException(), Perpetuum.Zones.PBS, using(), OnSummonSuccess(), OnEnterZone(), Initialize(), GetConstructionRadius() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, AcceptVisitor(), Use(), Update(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), OnUpdate(), IsInAlarmSwitchRange() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ITargetSelectionValidator, if(), foreach(), IsTargetSelectionValid(), CreateValidator(), TwoPointIslandValidator() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), ProductionInProgressRepository(), switch(), ToDictionary(), ProductionInProgress(), PauseProduction(), GetAllByFacility() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyOptimalRange(), ModifyCycleTime(), GetOrLoadParentEntity(), if(), GetParentRobot() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), SetIdExpr(), BuildUpsertThreshold(), BuildDeleteThreshold(), BuildRenameSet(), BuildInsertSet() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdatePlayerVisibility(), UpdateVisibility(), UpdateVisibilityOf(), IsVisible(), GetVisibility(), IsInRangeOf3D(), IsDetected() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, if(), while(), Perpetuum.Collections.Spatial, GetCells(), foreach(), GetCellCoordIndex() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, Perpetuum.Services.MissionEngine.Missions, MissionStandingRequirement(), ToString(), ToDictionary(), FromRecord(), MissionReward() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToDictionary(), ToPropertyModifier(), UpdateIfRelated(), ToString(), Perpetuum.Items, foreach(), AppendToPacket() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, Contains(), Perpetuum.Data, default(), GetValue(), GetStepper(), IsDBNull(), ToInsertString() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, while(), ToString(), for(), Distance(), CompareTo(), FindNextRoamingPosition() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Serialize(), ServerInfoManager(), ServerInfo, SaveServerInfoToDb(), Perpetuum.Services.Relay, Deserialize() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawMissionTargetLog(), DrawOneCategory(), MissionTargetSuccessLogEntry, FromRecord(), DrawEllipseOnPoint(), ArgumentOutOfRangeException() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithType(), WithVisibility(), WithSource(), Perpetuum.Zones.Beams, IBeamBuilder, WithSlot(), WithBulletTime() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), return(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), Get(), Create() (+4 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, while(), Perpetuum.Tests.Integration.Schema, ProcedureNameFromDocumentedFileName(), RoutineNames(), for(), StoredProcedureConformanceTests (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLoggerFactory(), IChannelLogger, ChannelLogger(), MemberJoin(), TopicChanged(), Perpetuum.Services.Channels (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), Perpetuum.Services.TechTree, CharacterTechTreeLogger(), CorporationTechTreeLogger() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, catch(), PerpetuumException(), foreach(), Perpetuum.Zones.PlantTools, GetTargetPlantType(), Deploy(), using() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Perpetuum.Zones.Beams, Remove(), Subscribe(), OnSubscribe(), Clear(), BeamService() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): Egg.cs, Update(), WaitForSummonersState(), Summoner(), OnSummonSuccess(), if(), BeginSummonState(), foreach() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertEnumerableStringObject(), if(), ConvertInt(), ConvertIntArray(), ConvertLong(), foreach(), ConvertFloat() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), return(), GetHashCode(), Perpetuum, FromDbDataRecord(), if() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, UpdateCategory(), RemoveComponent(), if(), AddComponent(), foreach() (+3 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.18
Nodes (11): Module.cs, BuildModuleInfoPacket(), Perpetuum.Modules, AcceptVisitor(), GetPropertyModifier(), GetPropertyModifiers(), ParentIsPlayer(), UpdateProperty() (+3 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, RemoveFromZone(), OnBeforeRemovedFromZone(), OnUpdate(), RemoteChannelDeactivated(), IsHostilePlayer(), Perpetuum.Zones.RemoteControl, AddThreat() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, ComputeChanges(), BuildInsertEntityWithStats(), BuildStatChanges(), AddIfChanged(), Perpetuum.AdminTool.Editing, RawSqlChange() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), PlantHarvester(), HarvestPlant(), PerpetuumException(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, if() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpNatDevice(), PmpSearcher(), Open.Nat.Pmp, if(), CreateSocketsAndAddGateways(), Discover() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, AcceptVisitor(), ConsumePlasma(), AddProperty(), SetupEffect(), NoxModule(), OnAction() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), CalculateValue(), Perpetuum.Zones.Blobs, if(), BlobHandler(), UpdateBlobLevel() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnDiscardClick(), Perpetuum.AdminTool.Views, OnPickCategoryClick(), OnDeleteEntityClick(), OnSaveClick(), OnAddStatClick(), InitializeComponent() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, while(), InitializeComponent(), OnAddClick(), OnReloadClick(), if(), OnRemoveClick() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, BuildUpdatePackage(), foreach(), BuildInsertPackageWithItems(), BuildInsertPackageItem(), BuildInsertPackage() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, if(), foreach(), RowsAffectedFor(), Perpetuum.Tests.Fakes.Data, lock(), Record() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, IStandingRepository, InsertOrUpdate(), DeleteNeutralStandings(), GetStandingForCharacter(), GetStandingLogs() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): SAP.cs, ExtendTimerOnce(), BroadcastSAPInfoPacket(), AppendTopScoresToPacket(), SAPPlayerInfo(), OnRemove(), if(), OnTakeOver() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, while(), RemoveEffects(), if(), OnEffectChanged(), Remove(), foreach(), ContainsToken() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnRemovedFromZone(), GetTeleportDescriptions(), GetSourceList(), if(), OnEnterZone(), AcceptVisitor() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, IsAnyRole(), GetRelatedRemoveAccess(), ClearRole(), GetHighestContainerAccess(), HasAllRoles(), HasRole(), SetRole() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Insert(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionStructures, Init(), switch(), GetIssuerCorporationByCategory(), ContainerLocator (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), Perpetuum.EntityFramework, if(), TierInfo(), return(), Equals() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, while(), LoadNicOutLast30Async(), LoadInsuranceCoverageAsync(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), LoadActivePlayerCountAsync() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetAll(), Delete(), DeleteMember(), Get(), UpdateMemberRole(), Perpetuum.Groups.Gangs, Update() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, WriteLog(), ToAggressorAI(), UpdateIndustrialTarget(), Update(), ToRetreatIndustrialDroneAI(), if() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, GetMySitesLog(), DoSiegeCorporationSharePayOut(), catch(), foreach(), DoSiegeCorporationSharePayOutAsync(), AddOwnerIncome() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ToString(), OnHandleMissionEvent(), ToDictionary(), ProgressCounter(), if(), AttachToUnit() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemScoreSum(), CreateFromDictionary(), BuildComponents(), ToDictionary(), OnBuild(), RobotTemplateFactory(), ModulesFromDictionary() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), ZoneRiftConfig(), ZoneRiftConfigRepository(), Perpetuum.Services.RiftSystem, GetMaxRifts(), CreateZoneRiftConfigFromRecord() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetOrAddHostile(), foreach(), if(), Contains(), ToDebugString() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), TryGetStanding(), WriteStandingLog(), Perpetuum.Services.Standing, GetStandingsList(), GetStandingLogs() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, GetHashCode(), CompareTo(), foreach(), FindSpawnPosition(), FindNextRoamingPosition(), while(), TryGetMaxHomeRange() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, OnEnterZone(), CreateWarmUpEnergyState(), GetChargeAmount(), GetDebugInfo(), CreateActiveEnergyState(), ToDictionary(), PostCoreSubtract() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), RelicZoneConfigReader(), GetTimeSpan(), GetMax(), GetZoneConfig(), GetZoneRelicConfiguration() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, ToDictionary(), Update(), while(), Perpetuum.Data, Insert(), foreach() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, WriteReportByType(), if(), foreach(), ArgumentOutOfRangeException() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, IProcessManager, foreach(), AddProcess(), if(), Start(), Stop() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TargetPropagatedPrimary(), TargetMostHatedOrClosest(), TargetRandom(), TargetClosest(), primaryLockSelectionStrategy(), CombatTargetSelectionStrategy() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectEnvironmentData(), CollectBlockingHeight(), ListEnvironmentDescriptions(), FromDictionary(), ToDictionary(), ToPosition() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, SplittableLootGenerator(), Perpetuum.Services.Looting, if(), foreach(), GetInfos(), GetGenerators() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, UpdateUnitVisibility(), Perpetuum.Zones.RemoteControl, UpdateVisibility(), IsInRangeOf3D(), HunterDrone(), IsDetected() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, if(), catch(), ExecuteAsync(), ServerStart(), while(), StartServer() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AddToDictionary(), Add(), ToString(), ResetToDefaultValue(), Multiply(), ArgumentOutOfRangeException(), NormalizeExtensionBonus() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Get(), Delete(), Perpetuum.Services.Channels, HasMembers(), IChannelMemberRepository, Insert() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), if(), IsInRange(), ModifyValueByOptimalRange(), SendModuleErrorToPlayer(), GetLineOfSight(), CreateBeam() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnFlockAdded(), OnFlockRemoved(), OnUpdate(), Log(), if(), AddFlock() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetPricePerSecond(), CheckFacilitySlots(), GetDockingBase(), foreach(), CreateSystemStorage(), InitConnected(), OnRemoveFromGame() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyChangeEventHandler(), GetUpdatedProperties(), OnPropertyChanged(), if(), GetEnumerator(), Perpetuum.Units (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Factory(), catch(), Expired(), CombatLogger(), Perpetuum.Zones.CombatLogs, Update() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, IsNeighbouring(), FromXY(), GetNeighbours(), GetHashCode(), ComputeDistrict(), ToString(), while() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CancelAllCorporationOrders(), AddMember(), PerpetuumException(), CanTransfer(), LogTransaction(), GetMemberRole(), if() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, if(), ConnectionSettingsWindow(), catch(), OnTestClick(), Perpetuum.AdminTool.Views, OnSaveClick() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsTimed(), AsyncProcess(), ToCompositeProcess(), Perpetuum.Threading.Process, if(), ToAsync() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, CompositeProcess(), AnonymousProcess(), AddProcess(), _updater(), Perpetuum.Threading.Process, Update() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, WriteLog(), ToHomeAI(), ShouldStopFleeing(), Update(), ToAggressorAI(), FillModuleActivators(), ComputeRetreatDistance() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, IsValidControllerService(), CreateUdpClients(), BuildUpnpNatDeviceInfo(), IsValidClient(), for(), ReadXmlResponse(), switch() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetAll(), foreach(), CharacterExtensionCollection(), TryGet(), if(), Perpetuum.Services.ExtensionService (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), ScanItems(), if(), ContainerScannerModule (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Factory(), BoundingArea(), SubmitMore(), Perpetuum.Zones.PBS, IsPointWithinRange(), Start(), HighwaySegmentInfo (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetAll(), AccountRepository, Delete(), GetAccessLevel(), Update(), Perpetuum.Accounting, Insert() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), if(), OutpostRelicManager(), Perpetuum.Services.Relics, MakeRelic(), RollNextSpawnTime() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, StaleLoginReportingTests(), TestSignInHandler(), private(), An_ordinary_login_reports_no_ghost_at_all(), Perpetuum.Tests.Unit, LoadAccount() (+3 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, AddUnit(), Enter(), GetPlayer(), IZone, GetUnit() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, GetPropertyModifier(), CheckCpuForModule(), CheckPowerGridForModule(), CamouflageUpdate(), CamouflageBonus(), InitProperties() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, BeginTransaction(), ChangeDatabase(), Close(), Open(), FakeDbConnection(), Dispose() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Insert(), GetCommon(), Perpetuum.Services.Sparks.Teleports, Update(), GetAll(), GetAllByCharacter(), Delete() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnUpdateToDb(), ExtractWithinRange(), OnInsertToDb(), OnLoadFromDb(), GetDebugInfo(), SetOnlineStatus(), Perpetuum.Zones.PBS.EnergyWell (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnConstructionLevelChanged(), OnOnlineStatusChanged(), SendNodeUpdate(), SendAttackAlert(), OnOrphanedStateChanged(), if() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), GetRobot(), GetOrLoadRobotForCharacter(), if(), Perpetuum.Robots, RobotHelper() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoByChoosenPosition(), foreach(), PickClosestTerminalForProduction(), GenerateFakeInfoForFetch(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoWithSearchOriginAndRandom(), if() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsItemResearchable(), IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), GetItemReserchLevelByCalibrationProgram(), GetProductionDuration() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, CanApplyEffect(), AddProperty(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), RemoteSensorBoosterModule(), OnError() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdatePrimaryTarget(), while(), SetPrimaryUpdateDelay(), if(), BuildPath(), SetLockForHostile(), CombatAI() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), BinaryStream(), AppendGuid(), AppendByteArray(), AppendLong(), AppendByte(), AppendInt() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, if(), SparkActivator(), Ice(), Perpetuum.Services.MarketEngine, PerpetuumException(), CreditActivator() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, Perpetuum.RequestHandlers, LoadAll(), HandleRequest(), if(), foreach(), ZoneSectorList() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), AccountWallet(), if(), GetBalance(), SetBalance(), PerpetuumException() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), HandleRequest(), SetItemName, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, for(), Perpetuum.Zones.Terrains.Materials.Plants, GetPlantInfoForClient(), GetSpreadingBasedWinnerPlantType(), GetPlantRule(), if() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems, Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, CreateAndEncryptFor(), GetCharacterFromEncryptedTicket(), Encrypt(), TryDecrypt(), using(), ZoneTicket() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), DeleteByID(), Perpetuum.Items.Templates, GetAll(), Insert() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Perpetuum.Services.EventServices, OnMessageReceived(), Log(), foreach(), AttachListener(), Stop(), Update() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, SetCurrentTargetOrder(), ToString(), LoadZoneTargets(), foreach(), CreateFromRecord(), CreateFromProgressUpdate(), GetRunningMissionsSql() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, foreach(), if(), while(), FileLogger(), Perpetuum.Log.Loggers, Flush() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Perpetuum.Services.Relay, Factory(), ConfigOnlyAllowAdmins(), if(), Build(), RelayInfoBuilder() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, foreach(), AddBonus(), ActiveBonuses(), GetBonusWithConditions(), RemoveBonus(), ToDictionary() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), OnNpcCreated(), LootGenerator(), AddMember(), Log(), Flock(), if() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, Perpetuum.AdminTool.Views, OnPreviewKeyDown(), Close(), InitializeComponent(), NewItemDialog(), PickCategoryMain_Click(), PickPrototypeCategory_Click() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), AddProperty(), SetupEffect(), ShieldGeneratorModule(), Perpetuum.Modules.EffectModules, if() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), RobotTemplateRow(), CreateNew(), OnIsQueuedChanged(), Perpetuum.AdminTool.Templates, OnPropertyChanged() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, ResetFinishedMissionsOnServer(), GetFinishedPeriodicMissions(), if(), FinishedMissionsClearCache() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, GetTargets(), OnRemoved(), if(), CorporationEffect, SetCorporationEid(), SetupEffect() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), CreateTransactionAsync(), Perpetuum.Data, CreateTransaction(), Query(), DbQueryFactory() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnFlockAdded(), foreach(), ToString(), OnUpdate(), RemoveFlock(), ResetDynamicDespawnTimer(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), return(), IsPublic(), AggregateFieldExtensions(), GetFormula(), if() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), HandleRequest(), UnpackItems, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), PBSTurret(), OnUpdate(), IsHostileCorporation(), if(), Enter(), EnergyStateFactory() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, TakeOverCeoRole(), Perpetuum.Groups.Corporations, ClearVolunteer(), IVolunteerCEOService, GetExpiredVolunteers(), GetVolunteer() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), ToDictionary(), GetHashCode(), Traverse(), Perpetuum.Services.TechTree, ToString(), GetEnablerExtension() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), TryAdd(), QuadTreeNode(), if(), for(), GetItems() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), foreach(), Perpetuum.Services.MarketEngine, if(), MarketCleanUpService(), CleanUp() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Perpetuum.Threading, Read(), ReadLock(), if(), TimeoutException(), Write() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), LoadFromClone(), AddConfigRow(), if(), Initialize(), HasDuplicateConfigColumns() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, AddAggModRow(), AddModPropertyRow(), foreach(), LoadFromClone(), RemoveAggModRow(), Perpetuum.AdminTool.NewItem (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, AddToWallet(), if(), walletFactory(), TransferCredit(), Perpetuum.Accounting.Characters, SubtractFromWallet() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Timeout(), SetParameters(), using(), CommandText(), DbConnectionFactory(), ExecuteNonQuery(), ExecuteSingleRow() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), UnequipAmmoToContainer(), InitAmmo(), CheckLoadableAmmo(), ClearChildren(), GetAmmo(), AddChild() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, Perpetuum.Services.Seasons, SeasonTier, SeasonCharacterPoints, SeasonLeaderboardReward, SeasonActivityRate, SeasonPackageItem (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, OnLogoutClick(), Close(), InitializeComponent(), MainWindow(), catch() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, Perpetuum.Services.ProductionEngine.Facilities, GetTimeExtensionBonus(), RealMaxSlotsPerCharacter(), InsuranceQuery(), GetInsuranceDays(), GetFacilityInfo(), GetFeeExtensionBonus() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): Entity.cs, BaseInfoToDictionary(), Entity(), foreach(), if(), OnRollbackTransaction(), OnPropertyChanged(), OnEnlistTransaction() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Update(), Stop(), FakeRequest(), Perpetuum.Tests.Fakes.Sessions, EnqueueAccount(), Start() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), Perpetuum.Zones.Teleporting, TeleportDescriptionRepository(), UpdateActive(), in(), if() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), foreach(), AddRow(), Initialize(), HasDuplicates(), ExtensionPickItem() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetActiveReinforcments(), OnSpawning(), ExpireWave(), FindSpawnPosition(), GetNextWave(), CheckReinforcements() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, for(), foreach(), Point(), if(), GetNeighbours(), Vector2(), ToPosition() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, TransportAssignment(), PaybackHalfCollateral(), PaybackReward(), if(), ReturnToLocalPublicContainer(), PaybackCollateral(), DeleteFromDb() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Perpetuum.Zones.RemoteControl, Save(), using(), SetTurretType(), OnUpdate(), OnBeforeRemovedFromZone(), catch() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), OnShowAllCategoriesClick(), OnApplyCategoryClick(), OnReloadClick(), OnNewEntityClick(), OnCategoryTreeSelectedItemChanged(), InitializeComponent() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, IsUpdateValid(), Create(), EnqueueMove(), foreach(), ProcessQueue(), Start(), StopAndDispose() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, while(), AffectedTile(), SendAffectedPositions(), if(), ProcessAffectedPositions(), DequeueTerraformingOperations(), EnqueueTerraformingOperation() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, if(), IsPositionValidForPlantingOrThrow(), IsWallAmountMatch(), for(), CheckNonConcreteAndThrow(), IsWallConditionsMatch(), PlantSeedDeployer() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent(), OnPropertyChanged(), ApplySnapshot(), CreateNew(), EntityDefaultRow() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), GetRandomModifier(), CalculateTime(), Perpetuum.Zones.Scanning.Scanners, if(), foreach() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, using(), UpdateRelics(), SpawnRelic(), while(), if(), AddRelicToZone(), DoGetRelicListDictionary() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, return(), IsActive(), if(), ProductionLine(), GetDecalibratedEfficiencies(), LoadByProductionId(), CalculateDecalibrationPenalty() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnHandleSocketException(), Disconnect(), if(), catch(), Receive(), while(), TcpConnection() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, ZoneExtensions, DrawEnvironmentForDecor(), DrawBlockingByDefinition(), CleanEnvironmentByUnit(), CleanBlockingByDefinition(), DrawEnvironmentByUnit(), DrawEnvironmentByDefinitionAndPosition() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, RemoveRow(), Perpetuum.AdminTool.Translations, Load(), InvalidOperationException(), TryAddKey(), Save(), TryAddLanguage() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), Rc4(), Perpetuum, Encrypt(), lock(), Decrypt() (+2 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, GetStorage(), GetAll(), foreach(), ToDictionary(), Perpetuum.Zones, ZoneConfigurationReader() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnError(), GetDamageBuilder(), AddProperty(), OnAction(), ModifyValueByReactorRadiation(), foreach() (+2 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, if(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest(), TradeAccept(), using() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): Item.cs, foreach(), CanStackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), AddPropertiesToDictionary(), StackTo(), Unstack(), if() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, WeatherService(), Load(), foreach(), StrongholdPlayerStateManager(), if() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Perpetuum, Get(), GetAll(), IReadOnlyRepository, IRepository, Insert() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamExpiredCallback(), Beam(), BeamBuilder(), Dispose(), Start(), NewBuilder() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), GetArtifactLoots(), DeleteArtifactsByMissionGuid(), GetArtifactInfo(), ArtifactRepository() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, for(), Clear(), Perpetuum.RequestHandlers.Zone, if(), ZoneCreateTerraformLimit, SetRadiusOnTeleports() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Set(), Perpetuum.AdminTool.Entities, Bit(), IsSet(), Describe(), foreach() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Perpetuum, action(), ExecutionTimeOf(), CreateUpdateProfiler(), if(), for() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, Open.Nat.Pmp, GetSpecificMappingAsync(), catch(), GetAllMappingsAsync(), GetExternalIPAsync(), ToString(), UnregisterMapping() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Perpetuum.Zones.Eggs, foreach(), Initialize(), OnSummonSuccess(), IsHostileFor(), if() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): Layer.cs, fixed(), CopyFromStreamToArea(), CopyAreaToByteArray(), if(), Perpetuum.Zones.Terrains, SetArea(), GetValue() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnEnterZone(), OnUpdate(), SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, Kill(), AuthorizedCorpOfficers(), foreach() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, if(), HandleRequest(), CharacterFittingPresetRepository(), CorporationFittingPresetRepository(), GetFittingPresetRepository(), SendAllPresetsToCharacter() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToIntArray(), ToLong(), while(), ToInt(), RobotTemplateEditorRepository(), Perpetuum.AdminTool.Templates (+2 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, switch(), if(), HandleRequest(), Perpetuum.RequestHandlers.Socials, PerpetuumException(), SocialConfirmPendingFriendRequest (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), foreach(), IsCategoryMatch(), catch(), ObjectiveFilterOption(), if(), BuildMaterialLists() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, if(), EquipmentSetsView(), OnFirstLoaded(), OnReloadClick(), OnAddMemberClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketModifyOrder(), if(), foreach() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert(), GetAll(), foreach() (+2 more)

### Community 622 - "Entity (Community 622)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), EffectiveAmount(), Perpetuum.Services.ProductionEngine, IsSkipped(), ProductionComponent(), ProductionLiveComponent (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, Perpetuum.Services.Relics, foreach(), IRelicLoot, HasValidLoots(), GenerateLoot(), GetRelicLoots(), RelicLootReader (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), CheckDeploymentAndThrow(), ApplyEffect(), GetTargetUnits() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), UpdateMovement(), if(), foreach(), SupportAI(), EnsureLock(), RunSupportModules() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, if(), BuildDelete() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, foreach(), ActiveEnergyState(), Enter(), EnergyStateFactory(), RefreshAll(), WarmUpEnergyState(), PBSHighwayNode() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), ChannelBanRepository, Ban(), Perpetuum.Services.Channels, IsBanned(), GetBannedCharacters() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, SetEvent(), EndEvent(), GetBonus(), Perpetuum.Services.EventServices, GetTimeRemained(), Update(), Start() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), NewToken(), GetHashCode(), EffectToken(), Equals(), if() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, Perpetuum.Tests.Integration.Content, Invariant(), FROM(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), if(), foreach(), ContentInvariantTests (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiers(), Perpetuum.Zones.Effects, GetEffectDefaultModifiersDictionary(), GetEffectInfosDictionary(), GetEffectInfo(), EffectHelper() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, InternalCreatePortMapAsync(), MappingException(), if(), NotSupportedException(), while(), CreatePortMapListen(), CreatePortMapAsync() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, CheckItemEnablerExtensions(), CheckExtensions(), Check(), Visit(), ItemEnablerExtensionChecker(), Perpetuum.Items (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), Perpetuum.AdminTool.NewItem, AddRow(), LoadFromClone(), Initialize(), foreach() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), AuraEffect, EffectTargetSelector(), ToString(), OnRemoved(), OnTick(), Perpetuum.Zones.Effects (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, PerpetuumException(), SparkTeleportUse(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmap(), SaveBitmapHelper(), Perpetuum.Zones, Bitmap(), if(), CreatePassableBitmap() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, BuildDelete(), BuildInsert(), if(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, if(), ArtifactScanner(), foreach(), CreateLoots(), SpawnNpcs(), Perpetuum.Zones.Artifacts.Scanners (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), SetConcreteCircle(), Perpetuum.Zones.Terrains, ClearConcreteCircle(), foreach(), CreateGarden(), action() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, foreach(), OnIsInDetailChanged(), OnShowPackagesChanged(), BackToList(), if(), ShowSeasons(), SeasonsViewModel() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), PBSCoreTransmitter(), Perpetuum.Zones.PBS.CoreTransmitters, if(), PBSActiveObjectAction(), ToDictionary() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, ZoneSmooth, return(), if(), HandleRequest(), foreach() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, if(), ToDictionary(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), switch(), CombatSummary() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAll(), GetAllByAccount(), NotImplementedException(), Remove(), Perpetuum.Accounting.Characters, CachedCharacterProfileRepository() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, MineralScanResultItem(), if(), Create(), return(), ToDictionary(), ToScanResult() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, AsyncProcess(), while(), catch(), if(), Update(), Perpetuum.Threading.Process (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, GetQueryDictionary(), foreach(), Perpetuum.Services.ProductionEngine, WriteSessionToSql(), ReprocessSession(), AddMember() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, foreach(), Perpetuum.AdminTool.Common, LookupCache, RefreshAllAsync(), RefreshTemplatesAsync(), while() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, foreach(), AdministerDelivery(), catch(), SendCommandWithTransportAssignmentsAndContainer(), if(), using(), PrepareDeliverOneAssignment() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), CheckConsistency(), CoinQuantity(), AcceptVisitor(), ToString(), LoadIssuer(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), if(), CreateItemRequestHandler(), CreateItem(), HandleRequest(), GetTargetContainer() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): Mission.cs, ArgumentOutOfRangeException(), switch(), GetSlimInfo(), if(), InitIssuer(), Mission(), LoadIssuer() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditChange(), SetCharacter(), Build(), Perpetuum.Common.Loggers.Transaction, SetCreditBalance(), TransactionLogEventBuilder, SetTransactionType() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsConfigMissionAvailable(), IsMissionRunningWithThisCategory(), IsCollectorAvailable() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IntervalTimer(), if(), action(), Reset(), Update(), IsPassed() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, UnicastAddresses(), Open.Nat.Utils, DnsAddresses(), IPAddresses(), ipExtractor(), IPAddressesProvider (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, if(), PowerGridProperty(), SimulateFitting(), DecayChanceProperty(), AddProperty(), CalculateValue(), CpuProperty() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), IsCorporationDefault(), LoadAllianceInfo(), SelectOpposingAlliance(), if(), GetAllianceEidByRace() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlock(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), GetMembers(), GetFlockOrThrow(), MembersCount() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, GoodiePackHandler(), CreateFromRecord(), for(), foreach(), RedeemDone(), Redeem(), RedeemableItemInfo() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Perpetuum.Items.Ammos, ModifyDroneMiningAmount(), Initialize(), ModifyDroneArmorMax(), ModifyDroneHarvestingAmount(), ModifyDroneDamage(), AcceptVisitor() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, CreateItemShopEntryFromRecord(), Buy(), foreach(), GetEntry(), IsInOperationRange(), ItemShopEntry(), Perpetuum.Services.ItemShop (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUpdate(), AcceptVisitor(), LandMine, IsInRangeOf3D(), GetNoticedUnits(), OnUnitsFound(), UpdateUnitVisibility() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, if(), catch(), AutoMarketConfigViewModel(), foreach(), QueueSave(), LoadAsync() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): Gate.cs, using(), UseGateWithCharacter(), Gate(), if(), OpenOrClose(), for(), HasAccess() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCorporation(), ToCharacters(), MessageBuilder(), SetCommand(), SetupMessageSender(), SetData() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnError(), OnRepair(), RemoteArmorRepairModule(), Perpetuum.Modules, OnAction(), if() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, ApplyEffectModifiers(), GetDamageBuilder(), CheckAccuracy(), CalculateValue(), AcceptVisitor(), switch() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), if(), ToDictionary(), ModuleInfo(), FittingPreset(), Perpetuum.Robots.Fitting (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Set(), Perpetuum.EntityFramework, EntityDynamicProperties, return(), Contains(), Remove(), Clear() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, GetAll(), Channel(), ChannelRepository(), Delete(), Update(), Perpetuum.Services.Channels (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, GetGangIDByMember(), DeleteMember(), Perpetuum.Groups.Gangs, UpdateLeader(), InsertMember(), UpdateMemberRole() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), Perpetuum.Modules.EffectModules, CreateEffect(), OnAction(), GetProperties(), if() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), if(), SetData(), PerpetuumException(), Perpetuum, foreach() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, if(), foreach(), CoveringAI(), BuildPath(), WriteLog(), UpdateMovement(), while() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingHandler(), StandingsHolder(), SendStandingDataChangedToHosts(), GetOrAddStandingHolder(), foreach(), OnStandingUpdated(), if() (+1 more)

### Community 624 - "Entity (Community 624)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, if(), CanUseAndCheckError(), CreateSuccessBeam(), AcceptVisitor(), Use() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), BuildInsert(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges(), foreach() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), GetTeleport(), Perpetuum.RequestHandlers.Zone, using(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), GetTeleportDescription() (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, IsBeamPublic(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CreateSuccessBeam(), AcceptVisitor() (+1 more)

### Community 621 - "Entity (Community 621)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, CharacterWallet(), switch(), OnCommited(), OnBalanceUpdating(), GetBalance(), SetBalance() (+1 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnNext(), OnError(), Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), HandleMessage(), IEventProcessor (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, if(), using(), ContainerFinder(), foreach(), ContainerMover (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), Perpetuum.AdminTool.ViewModels, Save(), RemoveSelectedStat(), EntityDetailViewModel(), EnqueueDelete(), Discard() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, SetValue(), Update(), OnPropertyChanging(), OnAfterPropertyChanging(), NullProperty(), CalculateValue(), if() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, using(), MarketAddCategory(), foreach(), if(), HandleRequest(), switch() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Perpetuum.Items.Templates, Get(), CreateRobotTemplateRelationFromRecord(), Init(), GetAll(), foreach() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), NpcDeathLogEvent, WriteLogEventToDb(), Write(), Perpetuum.Players, if() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), foreach(), CombatLogSaver(), Perpetuum.Zones.CombatLogs, CreateReportData(), if() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), if(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), IdleAI(), ToAggressorAI() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Perpetuum.Services.Channels, UnBan(), IsBanned(), UnBanAll(), GetBannedCharacters(), Ban() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, GetRegisteredMembers(), ClearMembersFromSql(), DeleteRegisteredMembers(), foreach(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, PBSRepairEnablerNode, PBSPrototyperEnablerNode, PBSReprocessEnablerNode, PBSMillEnablerNode, PBSRefineryEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Visit(), if(), RandomizeDirection(), BuildPacket() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, SendReplyCommand(), RemovePlayer(), Perpetuum.Zones, IZoneEnterQueueService, EnqueuePlayer(), GetQueueInfoDictionary() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, Prepare(), AcceptVisitor(), DoTerraform(), if(), FillBufferWithCurrentAltitude(), VisitTerraformingOperation(), ProcessAreaHelper() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), HunterPatrolAI(), if(), ToHunterApproachAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Visit(), if(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, foreach(), using() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Build(), AppendEntityInsert(), Perpetuum.AdminTool.NewItem, RawSqlChange(), if(), foreach() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), PublicContainer, Perpetuum.Containers, AcceptVisitor(), if(), GetOrThrow() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetCorporationApplications(), DeleteAll(), foreach(), GetApplications(), GetApplicationsByCharacter(), ToDictionary() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), foreach(), catch(), Perpetuum.AdminTool.ViewModels, EconomySinkEffectivenessViewModel(), OnIsLoadingChanged() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, if(), DirectMessenger(), ChatEcho(), HandleMessage(), using(), Perpetuum.Services.EventServices (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, catch(), AutoMarketViewModel(), CanRefreshNow(), Perpetuum.AdminTool.ViewModels, RefreshNow(), OnIsRefreshingChanged() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, SetFlags(), TerrainControlInfo, Perpetuum.Zones.Terrains, ClearAllConcrete(), HasFlags(), Equals() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, ClearTrade(), GetTrade(), if(), AddTrade(), lock() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), RefreshQueue(), Stop(), Start(), foreach(), Perpetuum.Services.Relay, EnqueueAccount() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, IsMatchingWithItem(), GetCalibrationDefaults(), GetResearchLevelByDefinition(), if(), GetResearchLevel(), ResearchKit() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, AddStandingInfoToDictonary(), IStandingController, IHaveStandingLimit, Perpetuum.Zones.PBS, ToString(), PBSStandingController() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), SelectOptimalLockTargetFor(), switch(), UpdateUnitVisibility(), Perpetuum.Zones.NpcSystem, UpdatePlayerVisibility() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), OnLoaded(), if(), SeasonsView() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), IsActivePresence(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence(), NpcReinforcementWave() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, foreach(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), if(), BuildDelete() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, if(), GetEffectiveRateLabel(), OnActivityTypeChanged(), OnPointsPerUnitChanged(), OnUnitScaleChanged(), OnPropertyChanged() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, SeasonRow(), if(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), DistanceFalloff(), ReverseTensionedEaseInEaseOut(), Perpetuum, DistanceFromLineSegment(), DirectionToVector(), Vector2() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, Perpetuum.AdminTool.Data, if(), catch(), ToSha1(), AuthenticateAsync() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), ToDictionary(), Perpetuum.Zones.Intrusion, if(), SaveToDb(), IntrusionSiteInfo() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnDoubleClick(), OnCancelClick(), OnOkClick(), InitializeComponent(), if(), Perpetuum.AdminTool.Views (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), ZonePBSFixOrphaned, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ToString(), if(), ArtifactInfo(), GenerateArtifactInfo(), DynamicArtifactInfo() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, ConsolidateStatistics(), ConsolidateStatisticsAsync(), Update(), Stop(), Start() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, RemoveFriend(), SetFriendSocialState(), ToDictionary(), GetFriends(), GetFriendSocialState() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, foreach(), OnUpdate(), GetTargetUnits(), OnEnterZone(), CheckDeploymentAndThrow() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, GetAll(), CreateLogEventFromRecord(), Perpetuum.Services.TechTree, values(), WriteLog(), GetLogEventRecords() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllMajorExtensions(), GetAllCorporationExtensions(), foreach(), GetAllSparkExtensions(), GetExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ReferenceEquals(), IsActivePresence(), DeactivatePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ToString(), SapAttackerPresence() (+1 more)

### Community 623 - "Entity (Community 623)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, catch(), PBSMakeConnection, if(), HandleRequest(), foreach() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Perpetuum.Bootstrapper.Modules, if(), Load(), foreach(), ArgumentOutOfRangeException(), TerrainsModule (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, CreateFromDbDataRecord(), if(), RareMaterialHandler(), Perpetuum.Zones.Terrains.Materials, RareMaterialInfo(), foreach() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), FromObject(), string(), Perpetuum.GenXY, IsEmpty(), GetHashCode(), ToDictionary() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, GetRelicListDictionary(), ForceSpawnRelicAt(), Perpetuum.Services.Relics, Stop(), Update(), Start() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, LoggersModule, if(), return(), LoggerCache() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, Update(), switch(), Start(), LockEventHandler(), Cancel(), AcceptVisitor() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, RunAction(), WriteLog(), TryGetNode(), GetNodesByArea(), GenerateNewNode(), foreach(), AddNode() (+1 more)

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, GetAll(), Delete(), Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUpdate(), AddLock(), OnUnitTileChanged(), OnEnterZone(), AcceptVisitor(), OnUnitEffectChanged()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, if(), foreach(), HandleRequest(), using(), SparkSetDefault(), Perpetuum.RequestHandlers.Sparks

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), IChannelRepository, Delete(), GetAll(), Insert()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), ZoneDrawRamp, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, MixValues(), RampSample

### Community 760 - "Entity (Community 760)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), LootItem(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), foreach(), GenerateNoise()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Start(), Reset(), Perpetuum.Timers, SetStart(), Update(), TimeKeeper()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, using(), ZonePutPlant, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), HandleRequest(), foreach(), TechTreeDonate(), using(), Perpetuum.RequestHandlers.TechTree

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TryInvokeStrategy(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetRandomTile()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, catch(), CanRefresh(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), TotalIn(), var()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToPacket(), ToString(), ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, LoadAll(), GetPresences(), Factory(), OnPresenceExpired(), _presenceFactory(), Update()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), catch(), DisplayException(), if()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Perpetuum.Services.EventServices, if(), public(), DiscordPinStateRepository, return(), Upsert()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnCommited(), CorporationWallet(), OnBalanceUpdating(), GetBalance(), Perpetuum.Groups.Corporations, SetBalance()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, OnApplyEffect(), CollectCoreConsumption(), GetTargetUnits(), foreach(), OnPropertyChanged()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeAreaUpdated(), CalculateSlope(), if(), SetValue(), Perpetuum.Zones.Terrains, OnAltitudeUpdated(), return()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Perpetuum.Groups.Corporations, Insert(), CreateVolunteerCEOFromRecord(), Delete(), Get(), Update(), NotImplementedException()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, if(), Find(), FindPositionWithinIsland(), RandomPassablePositionFinder(), while()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), foreach(), InitializeComponent(), AddFlockRowWindow(), OnCancelClick()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationVolunteerForCeo(), using(), PerpetuumException()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), ToDictionary(), SetTargetDefinition(), CollectComponentsFromIndustrialMissions(), SetComponentsFromRunningTargets(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), AddProperty(), AcceptVisitor(), if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), RenewMapping(), catch(), ReleaseMapping(), CreatePortMapAsync(), DeletePortMapAsync(), foreach()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), if(), CalculateValue(), SpeedMaxProperty(), switch(), Perpetuum.Units.ItemProperties

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, Perpetuum.Services.ExtensionService, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetRobotComponentExtensionBonus()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), Perpetuum.Services.Daytime, GameTimeInfo(), FromTime(), FromCurrentTime(), GetDayState()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, EquipmentSetBonusResult(), Compute(), EquipmentSetBonusCalculator(), Perpetuum.Robots.EquipmentSets, foreach(), if()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh(), AutoMarketRawMaterialsViewModel(), foreach(), catch()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): Effect.cs, Perpetuum.Zones.Effects, EffectEventHandler(), OnTick(), ApplyTo(), EffectFactory(), AppendToStream(), Update()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultDelete

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), CreateArtifactScanner(), BuildScanArtifactResultPacket(), using(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetDestinationZones(), foreach(), GetAll(), IMobileTeleportToZoneMap

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, ExpiringLosHolder(), if(), GetLineOfSight(), ResetLineOfSight(), UnitVisibility()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, if(), GetAngle(), for(), LineTo(), IsInRange()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, foreach(), if(), HandleRequest(), using(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), UpdatePositionById(), PerpetuumException(), MissionLocation(), GetRaceSpecificCoinDefinition(), if(), GetSolvableRandomMissionsAtLocation()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), if(), InitializeComponent(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnOkClick()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, PerpetuumException(), using(), if(), GateSetName, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 654 - "Entity (Community 654)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, SendReplyCommand(), OnQueueChanged(), if(), lock(), LoadPlayerAndSendReply(), ZoneEnterQueueService(), while()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), ParsePartIds(), PartRef(), ExportAsync(), Perpetuum.AdminTool.Export, var(), return()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, if(), CreateWithRandom(), _action(), TimerAction(), Update()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, CorporationRentHangar(), HandleRequest(), if(), using(), PerpetuumException()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), CreateInteractionBeam(), AcceptVisitor(), catch(), CreateSuccessBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), IsZero(), IsInRange(), Clamp(), if(), IsApproximatelyEqual(), Mix()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationVoteCast, HandleRequest(), PerpetuumException(), using()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseSpawnState(), GrowthState(), for(), GrowSpawnState(), if(), NPCBaseGrowthState()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, if(), catch(), AcceptSocketCallback(), Perpetuum.Network, Start(), ListenerHelper()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts(), FindArtifactPosition(), GenerateArtifacts(), foreach(), GetNextArtifactType()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), CalculateValue(), AddEffectModifier(), ApplyEffectModifiers(), OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, GetInfos(), GetGenerators(), Generate(), ILootGenerator

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), Factory(), DoTeleportAsync(), DoTeleport(), if()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), GetFriendSocialState(), foreach(), GetFriends(), Perpetuum.Services.Social, ToDictionary(), SetFriendSocialState()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, GangSetRole(), HandleRequest(), if(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, Perpetuum.Zones.NpcSystem, GetNextPresence(), GetActivePresence(), GetAllActivePresences(), HasActivePresence()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), PerpetuumException(), Get(), LoadAllConfig(), foreach(), Insert(), Perpetuum.Zones.NpcSystem.Flocks

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), Perpetuum.Modules, if(), DoExtractMinerals(), AcceptVisitor(), OnAction()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, ModuleActivator(), if(), Visit(), Update(), TryActiveModule()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI(), ToHunterSelfDestructAI(), ToHunterRetreatAI(), ToHunterPatrolAI()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Update(), RepathToTarget(), if(), HunterSelfDestructAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetLock(), CombatDroneAI(), if(), BuildPath(), while(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking, ILockVisitor, LockVisitor, VisitLock()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), Perpetuum.RequestHandlers.Markets, if(), HandleRequest(), ActivityEvent(), MarketBuyItem()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangKick(), if(), using(), PerpetuumException()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), Remove(), AwardPseudoThreats(), AddOrRefreshExisting(), IPseudoThreatManager

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckContainerType(), CheckFieldTerminalRange(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), CreateRobotTemplateFromRecord(), Get(), RobotTemplateReader, Perpetuum.Items.Templates, if()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), if(), InitializeComponent(), OnAddClick(), AddAutoMarketItemWindow(), Perpetuum.AdminTool.Views

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, if(), BuildScanResultPacket(), foreach(), OnTargetScanned(), UnitScannerModule, ScanItems()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, if(), ExtensionRevert, HandleRequest(), foreach(), using()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction(), if(), DoHarvesting(), AcceptVisitor()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), catch(), DoTeleportAsync(), TeleportWithinZone(), if(), Perpetuum.Zones.Teleporting.Strategies

### Community 848 - "Entity (Community 848)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, catch(), LoadAsync(), Perpetuum.AdminTool.ViewModels, Remove(), QueueSave(), AutoMarketTradeListViewModel(), AddItem()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendStartProgressBar(), SendPacket(), Perpetuum.Players.ExtensionMethods, foreach(), SendEndProgressBar()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, FromRows(), ArgumentException(), Empty(), foreach(), Perpetuum.Tests.Fakes.Data, if()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, ApplySnapshot(), CreateNew(), RobotTemplateRelationSnapshot, RobotTemplateRelationRow()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, NamedParameter(), Load(), InitItems(), EntitiesModule, foreach()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, BuildMessageBody(), catch(), BuildHttpWebRequest(), foreach(), MappingException(), GetXmlDocument()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), foreach(), if(), ChangeModule(), EquipModule(), return(), IsRobotAllowed()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, HandleRequest(), DockAll(), catch(), foreach(), using(), Perpetuum.RequestHandlers

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), IncrementPlayerScore(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), TryDequeue(), Perpetuum.Collections, Enqueue(), if(), PriorityQueue()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if(), ReturnCorporationOwnderItems(), using()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Perpetuum.Zones.Locking.Locks, if(), AcceptVisitor(), Equals(), ToString()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, MissionForceAbort(), CleanUp(), if(), CharacterCleaner(), Perpetuum.Accounting.Characters, ProductionAbort()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, foreach(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), MissionHandler(), SignalParticipationAsync(), if()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), Perpetuum.Services.ExtensionService, Equals(), ExtensionBonus(), GetHashCode(), if()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), if(), IsBlocking(), ToDictionary(), while(), PlantPhase

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), if(), AddSetThresholdViewModel(), foreach(), OnFilterTextChanged()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Perpetuum.AdminTool.NewItem, var(), Initialize(), AddEnablerExtension(), AddResearchCost(), AddTechTreeRow(), LoadFromClone()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), foreach(), FittingPresetApply(), if()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Start()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), ClearVolunteer(), AddVolunteer(), catch(), using(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, NotImplementedException(), Get(), CachedReadOnlyRepository(), GetAll()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, EndResearch(), if(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit(), return(), PerpetuumException()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, foreach(), BitItem(), ComposeValue(), AttributeFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, if()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), foreach(), Entry(), CategoryFlagsCatalog(), Describe(), Perpetuum.AdminTool.Entities

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, GetProductionCostByED(), GetProductionCostModByED(), IProductionCostReader, ProductionCostReader(), ProductionCost

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), lock(), catch(), CheckTradersAndThrowIfFailed(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, CommandsModule, GetCommands(), foreach(), Load()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), IWeatherService, SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers, Factory(), CorporationLogger(), GetHistory()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, Perpetuum.AdminTool.NewItem, LoadFromClone(), BasicPanelViewModel(), OnDefinitionNameChanged(), OnCategoryFlagsChanged(), SuggestDescriptionToken(), SuggestName()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceRepository(), Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceLoad

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using(), ZoneDecorDelete

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitTeleport(), TeleportUse(), if(), switch(), TeleportPlayerValidator(), VisitMobileTeleport(), ValidatePlayer()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, if(), GetByCharacter(), GetByAccount(), Add(), Stop(), OnSessionAdded(), SessionManager()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayQuantityAndReward(), PayAsMineral(), PayAsArtifact(), Log(), if(), MissionTargetRewardCalculator()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), if(), GetRandomTargetPosition(), ToDictionary(), TeleportDescription, Perpetuum.Zones.Teleporting

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), return(), InsuranceHelper(), if(), DeleteAndInform(), DeleteInsurance(), IsInsured()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Min_returns_the_lower_of_the_two(), Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), ValueTypeExtensionsTests, ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, if(), Create(), AcceptVisitor(), return(), InfiniteBoxContainer, Perpetuum.Containers

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, using(), SparkTeleportSet(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Get(), IsItemTrashed(), MoveToTrash(), Trashcan, return(), Perpetuum.Containers.SystemContainers

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), Get(), GetAll(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), FlockSnapshot, CreateNew(), FlockRow(), ApplySnapshot(), Perpetuum.AdminTool.Npc

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), OnAddClick(), InitializeComponent(), if(), AddSetMemberWindow(), Perpetuum.AdminTool.Views

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): Mapping.cs, IsExpired(), GetHashCode(), Equals(), Open.Nat, ShoundRenew(), ToString(), switch()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), MatchesAnyRoot(), BuildFilteredList(), CategoryFlagsMask(), GetTierLabel(), return(), Perpetuum.AdminTool.Packages

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, CombatEventArgs, DemobilizerEventArgs, DamageTakenEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, BuildAndAddToZone(), if(), SetOutpost(), SAPRelic, PopRelic()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, UpdateLoop(), while(), Start(), Perpetuum.Threading.Process, RemoveProcess(), AddProcess(), Stop()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), GetHistory(), Format(), MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, LogEventFormatter()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, SelectPrimaryTarget(), AttackHostile(), Enter(), Perpetuum.Zones.NpcSystem.AI, Exit(), Update(), ToActiveAI()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Start(), RandomMovement(), if(), Perpetuum.Zones.Movements, SelectRandomDirection()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Perpetuum.Services.Sparks, DeleteRelatedExtensions(), foreach(), Spark, ToDictionary(), SetRelatedExtensions()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, if(), foreach(), HandleRequest(), using(), MineralScanResultMove, Perpetuum.RequestHandlers

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), ResetTimer(), foreach(), CheckEnergySystemAndThrowIfFailed(), GetRobotComponent(), if(), InitComponents()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), EnergyDispersionEventArgs(), EnergyDispersionModule(), AddProperty(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules, if(), AddProperty(), AcceptVisitor()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, GetAll(), CreatePresenceConfigurationFromRecord(), Get(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, if()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader(), if(), catch(), GetAll(), CreateUnit()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, if(), GetByName(), AcceptVisitor(), return(), SystemContainer(), Perpetuum.Containers.SystemContainers

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, NpcsModule, Load(), if(), switch(), return()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), if(), AcceptVisitor(), BlurTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), Save(), ConnectionSettingsViewModel(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), var()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, IsAdminOrGm(), IsAnyPrivilegeSet(), IsAny(), return()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, in(), LogsToDictionary(), ClearLog(), and(), ContainerLogEntry, SaveToDb()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), LotteryItem(), AcceptVisitor(), if(), PickRandomItem(), Perpetuum.Items

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Invoke(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, PresenceWithNoFlocks()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, SetValue(), Commit(), Prepare(), Perpetuum.Data, GetValue(), Rollback()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), Unequip(), RegisterDamage(), SetRenewRequired(), switch(), SetupEffect(), Perpetuum.Modules.AdaptiveAlloy

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), ChatLogFormatter, Format(), ChatLogEvent(), ChatLoggerFactory(), Perpetuum.Common.Loggers

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Send(), TcpConnectionEventHandler(), Perpetuum.Network, ITcpConnection, Disconnect(), Receive()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadPlantRulesWithOverrides(), foreach(), if(), Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadRuleByName()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, Perpetuum.Containers, PerpetuumException(), GetMaximalQuantity(), AcceptVisitor(), CheckCapacityAndThrowIfFailed(), AddItem(), LimitedCapacityContainer

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), Delete(), Add(), NpcSafeSpawnPointsRepository()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateFromRecord(), CreateNpcBossAddSpawn(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnSpawned(), IRoamingPresence, Log(), OnUpdate()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, if(), Get(), Clear(), CharacterExtensions(), Perpetuum.Services.ExtensionService, Remove()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), VisitGravelLayer(), if(), Execute(), GenerateMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithAttacker(), if(), WithDamage(), WithExplosionRadius(), WithOptimalRange(), WithSourcePosition(), WithFalloff()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), Perpetuum.Services.Insurance, PayOut(), InsurancePayOut(), if(), InsuranceDescription

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, PerpetuumException(), using(), if(), HandleRequest(), GangSetLeader(), Perpetuum.RequestHandlers.Gangs

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, HandleRequest(), GetMissionLog(), if(), RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, IndustrialRemoteControllerModule(), if(), AddProperty(), CreateAndConfigureRcu()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Start(), AnonymousProcess(), Perpetuum.Threading.Process, Create(), Update(), Stop()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), Perpetuum.Robots.EquipmentSets, foreach(), ApplySetEffect(), if(), SetBonusEffectApplicator

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), if(), foreach(), WriteRobotPrices(), Update(), Perpetuum.Services.MarketEngine

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToDictionary(), HasRole(), ChannelMember(), Perpetuum.Services.Channels, ToString()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Perpetuum.Groups.Corporations, Get(), GetAnyInfoDictionary(), LoadCorporateInfo(), FlushCache(), ToDictionary(), RemoveFromCache()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), PerpetuumException(), if(), HandleRequest(), GangLeave(), Perpetuum.RequestHandlers.Gangs

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, using(), KioskSubmitItem, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, AddAmount(), ICentralBank, CentralBank, Update(), SubAmount()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), ProcessFirstDamage(), CalculateKersValue(), CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, foreach(), TakeDamage()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), ReloadItems(), AddItem(), Perpetuum.Robots, AcceptVisitor(), RelocateItem()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnAddClick(), OnReloadClick(), OnSaveClick(), InitializeComponent(), while(), Perpetuum.AdminTool.Views, RobotTemplateRelationsView()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Perpetuum.Accounting, if(), GetAll(), CreateMtProductFromRecord(), Get()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessEnquedAreas(), ProcessStuff(), Init(), if(), for(), foreach(), PBSHighwayHandler()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), InitializeComponent(), Close(), if(), Perpetuum.AdminTool.Views, OnFinishOrNextClick()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, ILayer, GetValue(), GetArea(), SetValue(), Perpetuum.Zones.Terrains, SetArea()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), TargetBlinderModule(), if(), AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootSnapshot

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, return(), ProduceDirection()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, if()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, foreach(), DeleteTree(), ForceUpdate(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework, LoadOrThrow()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, LoginViewModel(), Cancel(), LoginAsync(), switch(), OpenSettings(), Perpetuum.AdminTool.ViewModels

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, using(), foreach(), Perpetuum.Accounting, catch(), Stop(), Start(), Update()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, PerpetuumException(), CheckTargetConsistency(), Log(), if(), switch(), SetTargetPosition_ConfigTarget(), ResetMyDictionary()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), Perpetuum, if(), Command(), foreach(), CheckArguments()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, ItemShopBuy, if(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), if(), AddSetThresholdWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), while(), StartAsync(), MissionStartForRequest(), AdminMissionStartByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartMission()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), PresenceSnapshot

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, Perpetuum.Zones.Terrains, BlockingInfo(), HasFlags(), Equals(), SetFlags(), return()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), using(), if(), HandleRequest(), GangDelete(), Perpetuum.RequestHandlers.Gangs

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), if(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GetTerminalPositionsFromZone(), foreach(), GetRandomPointSpotsFromTargets(), GenerateMissionSpotsFromPositions(), MissionSpotStat(), if(), MissionSpot()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetAdditiveComponent(), GetMaterialExtensionBonus(), GetFacilityInfo(), foreach(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), PerpetuumException(), if(), CreateTMCoin(), AddInfoToDictionary(), Perpetuum.Services.ItemShop, CreateASICoin()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, for(), action(), IsNullOrEmpty(), default(), while(), return()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnSaveClick(), OnAddClick(), OnReloadClick(), NpcLootView(), InitializeComponent(), Perpetuum.AdminTool.Views, while()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), DoDecay(), if(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, OutpostDecay()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, GetUseResult(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, AddKeys(), DeliveryHelper(), Factory(), EnqueueProgressInfo(), if(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), LoadConfigAsync(), LoadPricesAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy, RecalculateAsync()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckContainerType(), CheckFieldTerminalRange(), using(), StackItems, Perpetuum.RequestHandlers.Zone.Containers

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnRemoved(), GangEffect, if(), GetTargets(), OnTick(), Perpetuum.Zones.Effects

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), Perpetuum.RequestHandlers.Trades, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), CreateArtifactFromRecord(), GetArtifactInfo(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), GetServerPosition(), FindQuaternionRotation(), DecorDescription, FindQuaternionRotationAndMirror(), GetHomogeneousPosition(), Perpetuum.Zones.Decors

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketOrdersViewModel(), OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), Translate(), RefreshAsync()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithOwner(), if(), EffectBuilder(), foreach(), Build(), WithDuration()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, foreach(), if(), IsRelated(), CalculateValue(), Perpetuum.Units, UnitProperty()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Update(), Perpetuum.Timers, Reset(), Extend(), ToString(), TimeTracker()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Save(), TryAddLanguage(), RemoveSelected(), TryAddKey(), TranslationsViewModel(), Perpetuum.AdminTool.ViewModels, Load()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): Npc.cs, SearchForMissionOwnerAndSubmitKill(), SetEP(), IsWalkable(), IsHostile(), EnqueueKill(), if(), Npc()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus(), Report(), Perpetuum.Services.Sessions, Update(), Stop(), Start()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), PerpetuumException(), CreateCorporationHangarStorage(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), Perpetuum.Services.TechTree, TechTreeService(), NodeUnlocked()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), AddProperty(), SupportRemoteControllerModule(), SetupEffect(), Perpetuum.Modules

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, if(), GetTrainingCorporation(), AcceptVisitor(), TrainingDockingBase(), return()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Stop(), Start(), SessionCountWriter(), Perpetuum.Services.Sessions, Update(), WriteSessionCountToDb()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, if(), for(), HandleRequest(), ZonePlaceWall, using(), Perpetuum.RequestHandlers.Zone

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), AddLanguageWindow(), OnAddClick(), InitializeComponent(), if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetRespawnTime(), OnMemberDead(), GetNextSpawnTime(), Perpetuum.Zones.NpcSystem.Flocks, ToDictionary(), ToString(), Update()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), foreach(), InitializeComponent(), AddPresenceRowWindow(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), IMineralNodeRepository, Delete(), GetAll()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), if(), HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 846 - "Entity (Community 846)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, SessionDiagnosticsTests, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), Perpetuum.Tests.Unit, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), OnModuleUse(), Perpetuum.Zones.Intrusion

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, MatchesFilter(), foreach(), if(), AddAutoMarketItemViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SignInInfo(), while(), SendQueueInfoToWaitingClients(), DequeueAccountInfo(), LoginQueueService(), lock(), if()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine, Visit(), ProfitingOwnerSelector

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), InitializeComponent(), NewTemplateWindow(), OnCancelClick()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, LoginWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), PwdBox_PasswordChanged(), if()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, IArtifactReader

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), foreach()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), IntrusionSAPGetItemInfo, HandleRequest()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), GetBaseEid(), GetAveragePriceByMarket(), InsertAveragePrice(), IsVisible(), Perpetuum.Services.MarketEngine

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), Update(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, ISearcher, Open.Nat.Discovery, Search(), Receive(), AnalyseReceivedResponse()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, Log(), if(), PerpetuumException(), BuildCommand()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), AcceptVisitor(), OnAction(), ModifyValueByReactorRadiation(), OnError(), Perpetuum.Modules

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, IIPAddressesProvider, UnicastAddresses(), Open.Nat.Utils, GatewayAddresses(), DnsAddresses()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, ExportScriptViewModel(), if(), CopyToClipboard(), SaveAs()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests(), Perpetuum.Tests.Unit, Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_reports_how_many_it_cleared()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, Pack(), if(), foreach(), ItemPacker, PerpetuumException()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), ForceDockAdmin(), ForceDock, Perpetuum.RequestHandlers, using()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, HandleRequest(), ZoneSetRuntimeZoneEntityName, Perpetuum.RequestHandlers.Zone, using(), if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), foreach(), if(), Perpetuum.Modules, OnAction()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Insert(), Get(), CharacterFittingPresetRepository(), GetAll()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, IAccountRepository, GetAccessLevel(), GetBySteamId(), Perpetuum.Accounting, Get()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, GetDebugInfo(), ToDictionary(), FeedWithItems(), PBSActiveObjectAction(), CoreFromEnergyWell()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckInactivePlayers(), if(), foreach(), CheckPlayersInRange(), UpdatePlayerScores(), PassiveHackingSAP()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), Detonate(), Arm(), IsArmed(), Perpetuum.Zones.Effects

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Perpetuum.Zones, GetNameByZoneId(), Get(), ZoneStorage

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, for(), CreateTerrainDataFilename(), while(), if(), LayerFileIO(), foreach()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetAllActivePresences(), GetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), HasActivePresence(), if()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), ExecuteHelper(), DbQuery(), foreach(), if(), Execute()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), GetGroupInfos(), TechTreeInfoService, GetPrices(), Perpetuum.Services.TechTree

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), ITechTreeService, GetUnlockedNodes(), AddInfoToDictionary()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, foreach(), AddGenerator(), CompositeArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): Trade.cs, GetItems(), Factory(), SendFinishCommand(), TransferItems(), SetOffer(), Perpetuum.Services.Trading

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, AddTrade(), GetTrade(), ClearTrade(), ITradeService, Perpetuum.Services.Trading

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), SetAlive(), incrementLifeSpan(), if(), PopRelic(), SetLoots()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanBlockingByDefinition(), foreach()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Perpetuum, ToString(), ToBytes(), Parse(), Message()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), TechTreeResearch, Perpetuum.RequestHandlers.TechTree, using(), HandleRequest()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, UpdatePlayerVisibility(), ProximityProbe, GetNoticedUnits(), AcceptVisitor(), Perpetuum.Zones.ProximityProbes, OnUnitsFound()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoSpawning(), ExpireWave(), CheckReinforcements(), DoBeams(), if(), OnSpawning()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnError(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, SetupEffect(), CanApplyEffect(), AcceptVisitor()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, foreach(), if(), HasDuplicatePointTypes(), RemoveEnablerExtension(), RemoveTechTreeRow(), RemoveResearchCost()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), using(), FittingPresetSave(), HandleRequest()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), for(), ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSRenameNode, if(), HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToRetreatCombatDroneAI(), Exit(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile(), Update()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, HandleRequest(), AccountGet(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), AcceptVisitor(), if(), LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), Perpetuum.Zones.Locking.Locks, Equals(), TerrainLock(), if()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, IsActivePresence(), INpcPresence, DeactivatePresence(), SetActivePresence()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, ItemShopList(), PerpetuumException(), HandleRequest(), if()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), if(), foreach(), SettingsLoader(), Perpetuum.Common

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), HandleRequest(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), catch(), foreach(), ZoneDrawAllDecors

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdmin(), TryParseAdminCommand(), commandMethod(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), Perpetuum.RequestHandlers, HandleRequest(), BaseListFacilities(), if()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), PerpetuumException(), AccountDelete(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), OnReloadClick(), OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor(), TerrainDegradeOperation()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, IntrusionScannerAmmo(), AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcDeleteSafeSpawnPoint, HandleRequest()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, GetAltitude(), Perpetuum.Zones, LOSResult, LineOfSight(), for(), CylinderIntersection()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetCommon(), GetAllByDockingBase(), GetAllByCharacter(), Perpetuum.Services.Sparks.Teleports

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Rollback(), _onCommit(), Commit(), InDoubt(), Perpetuum.Data

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, RiftSpawnPositionFinder(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, if(), while(), Update()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), for(), if(), IsBlocked(), ClearPlantBlocking(), DamageToPlantOnArea()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), HandleRequest(), BaseGetMyItems(), if(), Perpetuum.RequestHandlers

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), foreach(), if(), OnSpawned()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), PBSSetReimburseInfo, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterDelete()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, if(), CharacterGetProfiles(), foreach()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), GetCharacterHighScores(), Perpetuum.Services.HighScores, UpdateHighScore(), where(), HighScoreService

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, if(), GetAll(), CheckStanding(), ItemShop(), PerpetuumException(), UpdateGlobalPurchaseCount()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineSetRounds(), if()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RemoveAmmo(), if()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentTake, HandleRequest()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, AddEffect(), IZoneEffectHandler, OnEnterZone(), RemoveEffect()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, if(), EnumIntConverter, ConvertBack(), Convert()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost(), using()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), foreach(), Exception(), catch(), Discover(), if()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AcceptVisitor(), ArmorRepairerBaseModule(), UpdateProperty(), ArmorRepairModule(), AddProperty(), Perpetuum.Modules

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, IntIDGenerator(), LongIDGenerator(), CreateIntIDGenerator(), CreateLongIDGenerator(), Perpetuum.IDGenerators

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), UpdateChannel(), foreach(), DiscordIntegrationMessage(), ChannelManager(), if()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), NavigateToSeason(), ShowPackagesPanel(), OnPropertyChanged(), NewSeason(), LoadAsync()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, HandleRequest(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, using(), if()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneForceDeconstruct

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, OnTick(), InvulnerableEffect, if(), OnRemoved()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), AddTemplateRelationRowWindow()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Remove(), Contains()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Load(), Perpetuum.AdminTool.Settings, if(), AppSettingsStore, Save()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), if(), AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), CorporationDropRoles, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), GangRepository(), InsertMember(), if(), PerpetuumException(), foreach()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, if(), CreateMemberInZone(), Log(), ModifyRespawnMultiplier(), RespawnAllDeadNpcs(), NormalFlock()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, CoreBoosterModule(), ConsumeAmmo(), if(), OnAction(), Perpetuum.Modules

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), HandleRequest(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, foreach()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), PerpetuumException(), RespecToken, Perpetuum.Items, if()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, if(), OnGathererMaterial(), GathererModule(), Perpetuum.Modules, CalculateEp()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), OnApplyingEffect(), AddProperty()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), ApplyRobotPropertyModifiers(), foreach(), if(), AddProperty(), Module()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackers(), SapAttackersRepository, CreateFromRecord()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentOpen, foreach()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), if(), HandleRequest(), ProductionLineStart(), Perpetuum.RequestHandlers.Production

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, HandleRequest(), MissionDeliver(), using(), if(), Perpetuum.RequestHandlers.Missions

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, KioskInfo

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), if(), DeleteAllRegistered(), foreach(), CorporationDocument(), CorporationDocumentConfig()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), UpdateAggro(), SpreadAggro(), if(), NpcReinforcementSpawner(), CleanupAllAttackers()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, foreach(), GetCharacterIDs(), if(), ToCharacter()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, Perpetuum, using(), if(), for(), action()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, HarvestLogEntry, Perpetuum.Zones, EnqueueHarvestLog(), Factory(), while(), Update()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder(), Build(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountBan(), HandleRequest(), if()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), PresenceFlocksViewModel(), foreach(), catch(), Perpetuum.AdminTool.ViewModels

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), CachedTechTreeService(), NodeUnlocked(), Perpetuum.Services.TechTree

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, Update(), while(), fixed(), if()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, RemoveInvitesByGang(), Perpetuum.Groups.Gangs, GetInvite(), foreach(), if()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, Perpetuum.IO, ReadLayerAsByteArray(), CreateLayerPath(), MoveLayerFile(), CreatePath()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), Perpetuum.AdminTool.Views, InitializeComponent(), OnFirstLoaded(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), if(), EconomyInsuranceView(), OnLoaded()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, HandleRequest(), Perpetuum.RequestHandlers, if(), using()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), Dispose(), Create(), Perpetuum.Threading, AnonymousDisposable()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if(), HandleRequest()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, HandleRequest(), MarketFlush(), foreach(), using(), Perpetuum.RequestHandlers.Markets

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), Perpetuum.Groups.Gangs, Update(), ForceRemove(), GangInviteInfo()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), TryGetRobotFromZone(), switch(), foreach(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Perpetuum.Groups.Gangs, Stop(), OnGangDisbanded(), RemoveInvite(), foreach(), GetInvites()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, OpenConnection(), if(), InvalidOperationException(), DatabaseFixture(), Perpetuum.Tests.Integration.Infrastructure

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), Perpetuum.Tests.Integration.Infrastructure, Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), EnvironmentDiscoveryTests

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), LoadAccount(), if(), Perpetuum.RequestHandlers, SignInSteam()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, while(), RobotTemplateSlotViewModel(), CategoryFlagsMask(), OnModuleDefinitionChanged(), PopulateModulePicks(), Perpetuum.AdminTool.ViewModels

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), SetAlive(), Perpetuum.Services.Relics.Relics, ArenaRelic, PopRelic()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithTargetPosition(), WithSourcePosition(), BeamBuilder(), if(), WithDuration(), WithPosition()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnBackClick(), SeasonDetailView(), while()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, IEquipmentSetRepository, GetThresholds(), Perpetuum.Robots.EquipmentSets, Init(), GetSetIdsForDefinition()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onError(), _onCompleted(), AnonymousObserver(), _onNext(), Perpetuum.Reactive

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, ServerWideEpBooster, Perpetuum.Items, AddProperty(), Activate(), Initialize()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, Perpetuum.RequestHandlers.Markets, PerpetuumException(), if(), MarketGetDefinitionAveragePrice(), HandleRequest()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, MissionStart(), using(), if(), HandleRequest()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Update(), MiningLogEntry, EnqueueMiningLog(), Factory(), Perpetuum.Zones, while()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet(), if(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), CoTEffect, SetCorePerTick(), Perpetuum.Zones.Effects, if()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRemoveFacility()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), Perpetuum.EntityFramework, EntityDefaultOptions(), Position(), return()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetRegisteredCharacters(), ReloadRegistration(), Perpetuum.Zones.PBS, GetMaxRegisteredCount()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Logger(), Exception(), Perpetuum.Log, Error()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, IPresenceManager, GetPresences(), Perpetuum.Zones.NpcSystem.Presences, CreatePresence(), AddPresence()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), GetCalibrationDefaults(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, for(), Perpetuum.Services.ProductionEngine, Init(), WriteToSql(), ToDictionary(), Factory()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), TeleportWorldTargetHelper(), Perpetuum.Zones.Teleporting, if(), foreach()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, catch(), RebuildPickItems(), foreach(), RefreshFilter(), if(), OnPropertyChanged()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, action(), Factory(), Perpetuum.Zones.NpcSystem.Flocks, SetHomeRange(), FromDictionary(), WithIDGenerator()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): LandMine.cs, UpdateVisibility(), OnDead(), if(), CheckDeploymentAndThrow(), GetThis(), IsDetected()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AddKeyWindow(), OnAddClick(), OnCancelClick()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest(), AccountUnban(), if()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, if(), PackagesView(), OnReloadClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), if(), Perpetuum.RequestHandlers.Channels, HandleRequest(), foreach()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, if(), CorporationInviteReply()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), FillBufferWithCurrentAltitude(), return(), DisplaySlopesFromBuffer(), ExecuteTerraforming(), if()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_prices_query_runs_and_returns_the_expected_columns(), Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, HandleRequest(), CorporationHangarPayRent, using(), if(), Perpetuum.RequestHandlers.Corporations

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAllByPresence(), if(), GetAll(), FlockConfigurationRepository(), cast(), Delete()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, HandleRequest(), if(), PerpetuumException(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, CreateAndConfigureRcu(), HunterRemoteControllerModule(), Perpetuum.Modules, AddProperty(), SetupEffect()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), Perpetuum.ExportedTypes, HasFlag(), EntityAttributeFlags(), return()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem, CreateBossInfoFromDB(), NpcBossInfoBuilder(), if()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, PBSSetStandingLimit, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, if(), Perpetuum.RequestHandlers.Missions, using(), MissionReset(), HandleRequest()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, Perpetuum.RequestHandlers.Characters, PerpetuumException(), CharacterRename(), HandleRequest(), if()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, catch(), OnStateChanged(), if(), Perpetuum.Host

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, ProductionInProgressCorporation(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Production

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), CleanEnvironmentFromLayers(), CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns(), if(), foreach()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if(), IntrusionSetDefenseThreshold

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), AccountConfirmEmail(), PerpetuumException(), if(), Perpetuum.RequestHandlers

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), FirearmWeaponModule(), AddProperty(), Perpetuum.Modules.Weapons, CheckAccuracy()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableLong(), OfNullableInt(), Identifier(), Of()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToAggressorAI(), ToHomeAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter(), FillModuleActivators()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, HandleRequest(), using(), foreach(), Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), if(), GetFinishedAndLastMissions(), SelectAndStartRandomMission(), TriggeredMissionStart(), SelectAndStartConfigMission()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddWithStack(), AddMany(), if(), Perpetuum.Services.Looting, foreach()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), NewEntityWindow(), InitializeComponent()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterChanged(), CategoryFlagsPickerViewModel(), MatchesFilter(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, ToDictionary(), if(), SelectMany(), Perpetuum.Zones.Teleporting, foreach()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, ModifyValueByReactorRadiation(), AddProperty(), OnAction(), AcceptVisitor(), OnError(), Perpetuum.Modules

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint, HandleRequest(), using()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, if(), using(), ProximityProbeRemove, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), ShieldHardenerModule(), GetProperties(), UpdateAllProperties(), Perpetuum.Modules.EffectModules

### Community 987 - "Entity (Community 987)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, GetAllPublicDockingBases(), DockingBaseHelper(), CreateUnit(), UnitHelper(), if(), return()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, CharacterCheckNick(), catch(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, PlaceOneType(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), SendDrawFunctionFinished()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, BuildStatusMessage(), ExpiringPBSDockingBase(), if(), OnFirst(), using(), SendMailStatusAsync()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), Perpetuum.Modules, if(), DoHarvesting(), CreateBeam(), catch()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, if(), Factory, TryCreate(), Perpetuum, RegisterCreator()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), foreach(), Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDecorSet, HandleRequest(), if()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, HandleRequest(), PerpetuumException(), ZoneItemShopList, Perpetuum.RequestHandlers.Zone, if()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), if(), AcceptVisitor(), GetKioskInfo(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, if(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, HandleRequest()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), FromRecord(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportDelete(), using(), if(), HandleRequest()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, foreach(), using(), HandleRequest(), ForceFactionStandings(), Perpetuum.RequestHandlers.Standings

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), TryGetValue(), Clear(), Contains(), Perpetuum.Collections, ContainsKey()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogger, BuildCommand(), Perpetuum.Groups.Corporations, values(), if()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), GetCharacters(), GetPlayerOrThrow(), SendMessageToPlayers(), Perpetuum.Zones, GetPlayer()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_takes_a_reading_as_soon_as_it_starts(), Two_flags_on_one_account_with_no_session_are_both_counted()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, Perpetuum.Services.Sessions, DescribeStaleLogin(), Seconds(), DescribeCensus(), DescribeClosing()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), FindMyStructure(), for(), if(), foreach(), switch()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Update(), Perpetuum.Timers, Add(), foreach(), TimerList

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRefinery, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostPrototyper, OutpostResearchLab, OutpostMill

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), InsuraceFacility(), foreach(), GetInsurancePrice(), InsuranceBuy(), return()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), IProcess, Perpetuum.Threading.Process, Start(), Stop()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateUnlockedSparkFromRecord(), if(), SparkHelper(), SetSparkState(), CreateSparksListMessage(), UnlockSpark()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter, if()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Perpetuum, PerpetuumException(), if(), Check(), Argument()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), ChangeQueue, Perpetuum.AdminTool.Editing, Clear(), Add()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), AdvanceTarget_WithQuantity(), WriteSuccessLog(), PerpetuumException(), Advance_SimpleTarget(), MissionTargetInProgress()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, DistanceConstants, if(), foreach(), GetEnumDictionary()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, InsertToDb(), DeleteFromDb(), GetAllByCharacter(), Convert(), Converter

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), AddNpcLootRowWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, for(), if(), Perpetuum.Services.Relay, GoodiePack, ToDictionary()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, AddProperty(), SetupEffect(), StealthModule(), Perpetuum.Modules.EffectModules, CalculateCorePerTick()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), OnPropertyChanged(), if(), foreach(), ScoringModeOption(), ValidateStep1()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, GetHashCode(), ToString(), FromDelta(), IsBetween(), return()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Perpetuum.Zones.NpcSystem.AI, if(), Visit(), ProcessNpcThreats(), BodyPullThreatHelper()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), if(), ArmorHardenerModule

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), GetTeleportDescriptions(), ToDictionary(), Perpetuum.Zones.Teleporting, if()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitMobileTeleport(), VisitTeleport(), VisitMobileWorldTeleport()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, if(), foreach()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, FindUnsupportedKeywords(), catch(), Perpetuum.Data, foreach(), if()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, DivideTicks(), Min(), Max(), Perpetuum, Divide(), Average()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), Factory(), GetAverageWorldPriceByComponents(), GetDefaultPrice(), GetAveragePrice()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), while(), VisitLiquidLayer(), CompareTo(), VisitOreLayer()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, IEnvironmentHandler, Perpetuum.Zones.Environments, CollectEnvironmentFromPosition(), SampleEnvironment(), ListEnvironmentDescriptions()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetIntrusionLootInfos(), GetFlockLootInfos(), Perpetuum.Services.Looting, GetNpcLootInfos(), ILootService

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems(), GenerateLoot(), if(), TrainingArtifactLootGenerator()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), catch(), ZoneDrawDecorEnvByDef, foreach(), Perpetuum.RequestHandlers.Zone

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetDelete

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnTakeOver(), IncrementNpcScore(), IncrementPlayerScore(), foreach(), OnDamageTaken(), Perpetuum.Zones.Intrusion

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters, CharacterWizardData(), LoadCwData(), HandleRequest()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDeconstruct(), GetByTargetDefinition(), ComputeAmountOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), ActiveEnergyState(), PBSArmorRepairerNode(), EnergyStateFactory(), if(), foreach()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), CheckActiveModules(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), Perpetuum.AdminTool.Views, InitializeComponent(), OnFirstLoaded(), await()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Perpetuum.PathFinders, _calculator(), Heuristic(), Calculate()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnConfirmClick(), OnCancelClick(), Perpetuum.AdminTool.Views, ConfirmSqlWindow(), InitializeComponent()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, GangInvite(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnNameChanged(), OnPropertyChanged(), OnItemCountChanged(), Perpetuum.AdminTool.Packages

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, if(), using(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), Build(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, values(), DeleteArtifact(), ZoneArtifactRepository(), InsertArtifact()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, using(), if(), HandleRequest(), CorporationHangarSetAccess

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, OnSubscribe(), Subscribe(), Update(), Perpetuum.Services.Daytime, if(), GetCurrentDayTime()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, Insert(), GetAll(), UpdateActive(), ITeleportDescriptionRepository

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, DirectPresence(), for(), Perpetuum.Zones.NpcSystem.Presences, _flockConfigurationBuilderFactory(), LoadFlocks(), CreateFlockConfigurationBuilder()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach(), using(), MissionFlush()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetZone(), SetType(), SetTargetTeleport(), SetSourceTeleport(), SetSourceZone()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow(), InitializeComponent(), OnOkClick(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), EventListenerService(), lock(), catch(), if(), PublishMessage()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), HandleRequest(), GetMyKillReports, Perpetuum.RequestHandlers, switch()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), HandleRequest(), GetDefinitionConfigUnits(), GetDefinitionConfigDict(), Perpetuum.RequestHandlers

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, using(), if()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), Repair(), Perpetuum.Items, ItemRepairer, foreach()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, OnPropertyChanged(), TranslationRow, HasValue(), if()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), HandleRequest(), FieldTerminalInfo, if(), Perpetuum.RequestHandlers.Zone

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository(), Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, Insert()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), GetCharacterHighScores(), GetHighScores(), Perpetuum.Services.HighScores, IHighScoreService

### Community 980 - "Entity (Community 980)"
Cohesion: 0.29
Nodes (7): IState.cs, _onEnter(), _onExit(), Perpetuum.StateMachines, IState, Create(), _onUpdate()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, Perpetuum.Groups.Gangs, GetInvites(), IGangInviteService, RemoveInvite(), AddInvite()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Insert(), Delete(), IZoneUnitRepository, Update()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), IIndustrialValueManager, Contains(), Remove()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, HandleRequest(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), CorporationSearch, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), foreach(), CompositeLootGenerator(), GetInfos()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items, GetPropertyModifier()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), BaseGetInfo()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), GetContainersWithItems(), Container, GetOrThrow(), Perpetuum.Containers

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), if(), CollectReprocessSession(), Reprocessor(), RealMaxSlotsPerCharacter()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, if(), Start(), Perpetuum.Threading.Process, Stop(), catch()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, Initialize(), AddProperty(), RemoteControlledUnit

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), InitStateMachine(), WithinRangeOfNPCBase()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), InverseBoolConverter, Convert(), Perpetuum.AdminTool.Common

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), Perpetuum.Zones.Training, TrainingKillSwitch, UseItem()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, RebuildSlots(), foreach(), PopulatePicks(), if(), LoadFromGenxy()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetReinforceOffset

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), HandleRequest(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), foreach(), UnitPropertiesUpdatePacketBuilder()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, SendStateToClient(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), TryInvokeCommand(), ParseAdminCommand(), if(), AdminCommandRouter()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, MaterialInfo, ToItem(), ItemInfo()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), ZoneExtensions, Perpetuum.Zones, FindContainerOrThrow(), foreach()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, Visit(), SelectSpawnPosition(), UndockSpawnPositionSelector

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), Update(), Enter(), ToRetreatIndustrialDroneAI()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Ground(), GetRandomPosition(), Perpetuum, GetCenter()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, Convert(), LongToForegroundConverter, ConvertBack()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList(), LoadExtensionCategories()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), HandleRequest(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Perpetuum.Tests.Fakes, Log(), Clear()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), ZoneManager, Perpetuum.Zones, IZoneManager, GetPlayer()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationRename(), HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), EpForActivityDailyLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Perpetuum.AdminTool, Shutdown()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Perpetuum.Converters, DelegateConverter(), Convert(), _converter()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), return(), TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node(), GetHashCode()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), Perpetuum.Players, Build(), ErrorPacketBuilder()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToDictionary(), Perpetuum.Groups.Corporations, VolunteerCEO, ToString()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor(), Update()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Start(), if(), Update(), GangInviteService(), AddInvite()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsNotNull(), IsInRange(), ArgumentNullException(), Open.Nat.Utils, IsTrue()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneNpcFlockSetParameter

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, GetCredit(), SetCredit()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationMyStandings()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), foreach(), Log(), Perpetuum.Log.Loggers

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, RandomCalibrationProgram(), foreach(), SetComponents(), if(), CollectComponentsFromMission()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, RequestInfiniteBox

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), Perpetuum.Collections, GetEnumerator(), Contains()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedAndLastMissions(), GetOptionsByRequest(), GenerateConfigMissionOptions()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), foreach(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed(), return()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), Destination(), GetById(), CustomRiftConfigReader(), CustomRiftConfig()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationCapsuleRecord(), Activate(), Perpetuum.Items, CalibrationProgramCapsule()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, Perpetuum.Items, GetByDefinition(), Init()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailOpen, using()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while(), RobotTemplateRelationRepository()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest(), MarketTaxChange

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), AddNews, using(), Perpetuum.RequestHandlers

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), ConnectionSettings, if(), Perpetuum.AdminTool.Settings

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, CalculateGridSize(), Grid

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), Perpetuum.RequestHandlers.Production, ProductionRefine(), HandleRequest()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationSetColor

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), Perpetuum.Services.Weather, _onNext()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Update(), Enter()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTargetProduction(), Visit_MissionTarget(), Visit_MissionStructureTarget()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnStateChanged(), AcceptVisitor(), OnAction(), CanApplyEffect()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, ProductionReprocess(), using(), HandleRequest()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, CheckBlockingAndThrow(), GateDeployer(), Deploy()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), CheckResult()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, FindClosestWalkable(), Find(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects(), catch()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, Dispose(), PlayerMoveCheckQueue(), catch(), if(), PlayerMoveChecker()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), PseudoThreat(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, MarketStateRequestHandler(), GetMarketState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, IsRelated(), foreach(), AddEffectModifier(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), GoodiePackRedeem()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), OnFlockRemoved(), if(), InterzonePresence(), InterzoneRoamingPresence()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), Perpetuum.AdminTool.Loot, NpcLootRepository(), LoadAllAsync()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), if(), LimitedBoxContainer, Perpetuum.Containers

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, Perpetuum.RequestHandlers, if(), EnableSelfTeleport(), HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, GetBySteamId(), FakeAccountRepository(), Update(), Insert(), Perpetuum.Tests.Fakes.Sessions

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), foreach(), HandleRequest()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationForceInfo

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), OnConnectionCreated(), Init(), OnSave()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, WarmUpenergyState(), EnergyStateFactory(), ActiveEnergyState(), if(), PBSFacilityUpgradeNode()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, if()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, PlantRule(), GetBlockingHeight(), return(), ToString(), CheckConsistency()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), WithDefinition(), FlockConfigurationBuilder(), With(), SetID()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), IPresenceConfigurationReader, Get(), Perpetuum.Zones.NpcSystem.Presences

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter(), ToActiveAI()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), lock(), if(), OnRequipUnit(), ProcessDamage()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Get(), Remove(), ICharacterExtensions

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, using(), MassMailSend, HandleRequest()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, GetAll(), CorporationFittingPresetRepository(), Get()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), SendRobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), GetLootItems(), IsInAssignment(), foreach(), if()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), IAltitudeLayer, Perpetuum.Zones.Terrains, GetAltitude(), GetValue()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetLayerByType(), GetMaterialLayer(), Perpetuum.Zones.Terrains, ITerrain

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), Log(), DelegateLogger(), Perpetuum.Log.Loggers

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, using(), ProductionPrototypeStart(), HandleRequest()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), using(), ProductionResearch(), Perpetuum.RequestHandlers.Production

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, GetCredit(), ICharacterCreditService, Perpetuum.Accounting.Characters, SetCredit()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetMessage(), GetPlayerKiller()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), if(), StopProcess(), catch(), ProcessManager()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), if(), Perpetuum.Timers, GlobalTimer()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, CorporationVoteStart, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionGetCPRGFromLine()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, Perpetuum.Services.Seasons, OnCharacterLogin(), ISeasonService, RecordActivity()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, for(), Perpetuum.Zones.Terrains, IsValidPosition(), if()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), PBSEnergyWell(), if(), SaveToDb(), foreach()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnAction(), Perpetuum.Modules, OnError(), AcceptVisitor(), AddProperty()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), CopyFromStreamToArea()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), Create(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, Tag(), ITaggable, GetTagger()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, for(), HandleRequest(), ZoneCopyGroundType()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), if(), Init(), Dispose(), using()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter(), Init()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), PBSActiveObjectAction(), LazyInitCycleTime(), OnUpdate(), Perpetuum.Zones.PBS

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, if(), MissionArtifactGenerator(), GenerateArtifacts()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentDeliver

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Enter()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), Update(), Perpetuum.Services, ArtifactRefresher

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionMySitesLog

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, MarketCleanUp(), HandleRequest(), foreach()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), Perpetuum.Services.ExtensionService, ToDictionary(), ExtensionInfo()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), RemoveFromContainer(), ToDictionary(), Perpetuum.Services.ItemShop, CheckGlobalLimit()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), SpawnRift(), RiftManager()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), WreckBeamBuilder(), Perpetuum.Units

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteApplication, if()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), CheckSlope(), for(), UpdateSlope(), SlopeLayer()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, Create(), if(), EntityFactory()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, HandleRequest(), UpdateNews, using()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, HandleRequest(), SignOut, using()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), StackSelection, HandleRequest(), Perpetuum.RequestHandlers

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, IArtifactRepository, DeleteArtifact()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, LayerAreaUpdated(), LayerUpdated(), INotifyLayerUpdated

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), AddReader()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DoExtractMinerals(), if(), foreach(), DrillerModule(), CheckEnablerEffect()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetVisibleUnits(), UpdateVisibility(), if(), GetThis(), CreateInfoDictionaryForProximityProbe()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, RobotTemplatesModule, CachedRobotTemplateReader(), Load()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, ArtifactLoot(), GetLootItemBuilder(), IArtifactLoot

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, HandleRequest(), TransportAssignmentSubmit, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), Perpetuum.RequestHandlers.Standings, HandleRequest(), if()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, lock(), Install(), if(), Perpetuum.Tests.Infrastructure

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateBuild(), using()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, ToString(), PresenceConfiguration(), DirectPresenceConfiguration()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Dock, using(), Perpetuum.RequestHandlers.Zone

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, GetRifts, if(), HandleRequest()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), Log(), switch(), Perpetuum.Log.Loggers

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, if(), AccountCreate(), HandleRequest()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, SetDecor(), return(), if(), catch(), DecorHandler()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), Perpetuum.Robots, foreach(), RobotSetup()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Scanner(), Factory()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), if(), WriteLog(), GetHashCode(), AddWeight()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, InsertArtifact()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, FieldEccmEffectGenerator(), ApplyFieldEffect(), if(), GetTargetsByPosition(), AddProperty()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Perpetuum.Zones.Artifacts, ToString(), Artifact()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, ToString(), int(), if(), GetHashCode()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSBreakConnection

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Perpetuum.Zones.PBS, if(), Update()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionCreate()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Perpetuum.Reactive, Dispose(), Observer, Subscribe()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState(), CheckPvpState(), CheckFieldTerminalRange()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionRandomPoints(), foreach(), HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, GenerateTerritoryDictionary(), PBSGetTerritories, foreach()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), MissionStartFromZone()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), Create()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), LoadAveragePrice(), if(), Perpetuum.Services.MarketEngine

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, Init(), catch(), RecalculatePricesAndRenewOrders(), using(), if()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, toDictionary(), Perpetuum.Services.Mail, if()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, HandleRequest(), MailMoveToFolder, Perpetuum.RequestHandlers.Mails, using()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, ChannelCreate(), HandleRequest(), using()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, using(), while()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, SparkExtensionsReader, foreach()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), Perpetuum.RequestHandlers, RedeemableItemList(), HandleRequest()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), HandleRequest(), Perpetuum.RequestHandlers, GetAggregateFields()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, NullLootGenerator, Perpetuum.Services.Looting, GetInfos(), Generate()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, GangModule(), Perpetuum.Modules, AddProperty(), SetupEffect()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, GetBeamDelay(), if(), GetBeamByDefinition()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ToString(), Threat(), Multiply()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), builder(), AnonymousBuilder(), Perpetuum.Builders

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, UpdateControlInfoWithinRange(), for(), if(), ProcessCircleHardEdge(), using()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), Activate(), AcceptVisitor(), GetTeleportDescriptions()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationPayOut

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Init(), Perpetuum.Items.Templates, GetAll(), CachedRobotTemplateReader()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, GetEffect(), TryGetGameTimeMessage(), TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), foreach(), Perpetuum, DateTimeOffset(), Clear()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneUploadScanResult()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): Zone.cs, MeasureUpdate(), UpdateSessions(), if(), UpdateUnits(), foreach()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), foreach(), return()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), ToDictionary(), if(), Perpetuum.Services.Sparks

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances(), GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, GetStanding()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateOreNPCSpawn()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, HandleRequest(), MissionResolveTest(), Perpetuum.RequestHandlers.Missions, if()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), SendReimburseInfo(), PBSGetReimburseInfo, Perpetuum.RequestHandlers

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, using(), HandleRequest(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetName, HandleRequest()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, SocialService, GetCharacterSocial(), if()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetNodes(), CachedTechTreeInfoService(), GetGroupInfos()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), ToDictionary(), Perpetuum.Services.Social, FriendInfo()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), Update(), Perpetuum.Zones.Movements, NullMovement

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), ApplyFieldEffect(), FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), if()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), SparkTeleportRepository(), PerpetuumException(), if(), CreateFromRecord()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, IsGroundTypeFilled(), PickRandom()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Insert(), Perpetuum.Robots.Fitting, Delete(), Update()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, using(), MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, ToEnumerable(), while(), return(), Perpetuum.Data

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, if(), CharacterTransactionLogger, BuildCommand()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), JumpAnywhere(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), OnCommited(), GetBalance(), Wallet(), Perpetuum.Wallets

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), Perpetuum.RequestHandlers, MineralScanResultUploadFromItem, HandleRequest()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Builder(), Perpetuum.Common.Loggers.Transaction, TransactionLogEvent

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), Perpetuum.RequestHandlers.Production, ProductionCancel(), HandleRequest()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, DoTeleport(), ITeleportStrategyFactories

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetAllRaceExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), ExtensionReader()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), SendToAll(), SendToOne(), GetMember(), Channel()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), PresenceManager(), if(), AddPresence(), foreach()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), var(), Perpetuum.AdminTool.Economy, while(), LoadCategoryRowsAsync()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), ToDictionary(), Validate(), Create(), Perpetuum.Items.Templates

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadAggregateFieldsAsync(), LoadAllSetsAsync()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, GetTeleportDescriptions(), ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, Activate()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear, HandleRequest(), using()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), Perpetuum.AdminTool.ViewModels, AddSetMemberViewModel(), OnFilterTextChanged(), foreach()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, RedeemableItemActivate()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), if(), Build()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Build(), IsPassable(), Generate(), Perpetuum.Zones.Terrains, while()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, CharacterTransferCredit, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), IN(), for(), LoadAsync()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, Factory(), GetOrAddCorporation(), HandleCorporationCommand(), switch()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, using(), AutoMarketRepository(), new(), if(), while()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Load(), Perpetuum.Bootstrapper.Modules, RelicsModule

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionAbort()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, foreach(), HandleRequest(), CharacterList(), Perpetuum.RequestHandlers.Characters

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), FlockSummary, FlockLoad, Perpetuum.AdminTool.Npc, LoadByPresenceAsync()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, if(), Visit(), OnMineralScanned()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), BaseSelect

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelLeave()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), Perpetuum.RequestHandlers, ChangeModule(), HandleRequest()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, OnCloseClick(), InitializeComponent(), ExportScriptWindow(), Perpetuum.AdminTool.Views

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneDrawBeam, HandleRequest()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), IBlobHandler, UpdateBlob(), Perpetuum.Zones.Blobs

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility(), OnPBSStopFacility(), catch(), using()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, if()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), Perpetuum, foreach(), if()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindSpawnPosition(), FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentDelete, HandleRequest(), if()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, Perpetuum.Host.Requests, HandleRequest(), IRequestHandler, RequestHandlerProfiler()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Perpetuum.Log.Formatters, _formater(), Format()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), DeliverSingleMission(), PerpetuumException(), DeliverMissionByRequest()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToDictionary(), Perpetuum.Items, ToString(), randomQuantity(), GetHashCode()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), Perpetuum.RequestHandlers, HandleRequest(), GetZoneInfo()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), Perpetuum.RequestHandlers, TransferData(), if()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), if(), for(), GetNames(), return()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo, if(), HandleRequest()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Perpetuum.Items, Unpack(), ItemUnpacker

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, switch(), IContainerAccessChecker, CheckDockedState(), Create()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI, Exit(), ToAggressorAI()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using(), MarketInsertStats

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), Perpetuum.Modules.Terraforming, OnAction(), CreateBeam(), ConsumeAmmo()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneDrawDecorEnvironment, HandleRequest()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems(), Perpetuum.RequestHandlers

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), HandleRequest(), lock(), Perpetuum.RequestHandlers.Trades

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Exception_is_recorded_as_an_exception_event(), Perpetuum.Tests.Unit, Info_is_recorded()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneItemShopBuy

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, HandleRequest(), CharacterSearch, if(), Perpetuum.RequestHandlers.Characters

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, DoGiveExtensionPointsToAccounts(), WasExtensionPointsCheckToday(), Update(), Perpetuum.Services.ExtensionService, GiveExtensionPointsService

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), if(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, ZoneClearLayer, switch(), HandleRequest()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, switch(), GetValueByPlantType()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), CreateFromDictionary(), OnValidate(), ToDictionary(), Perpetuum.Items.Templates

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, HandleRequest(), ProductionRepair(), Perpetuum.RequestHandlers.Production, using()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionScaleComponentsAmount()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, EffectPacketBuilder(), Build(), if()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, using(), ForceStanding(), HandleRequest()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionTest()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetList, HandleRequest()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest(), CorporationCreate()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, if(), GetIntrusionSiteInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), ZoneRemoveByDefinition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), ProductionHistory, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), FiniteStateMachine, Update(), Perpetuum.StateMachines

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, Update(), ServerInfoService(), if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, HandleRequest(), if()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask(), IsAllNotIdle(), Update()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLootGenerator(), RelicLootItems(), if(), RelicLoot()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), while(), for(), Perpetuum.Collections.Spatial, foreach()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, RegisteredPlayer(), OnPeriodOver(), AlarmSwitch(), foreach(), if()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetConnectionWeight, using(), HandleRequest()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct, HandleRequest(), using()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, MissionAdminTake(), HandleRequest(), using()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory(), ExtensionHistory()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, GetNodes(), ITechTreeInfoService

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), OnUpdating(), OnUpdated(), OnAreaUpdated(), Layer()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, OnSummonSuccess(), Initialize(), NpcEgg

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), return(), if(), DecreaseMedicineAmount(), WallHealerDeployer()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, ZoneClearWalls, HandleRequest(), if()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, if(), AreaBombDeployer(), CanDeploy()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, HandleOffensivePVPCheck(), ScanItems(), ItemScannerModule(), BuildScanResultPacket()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Deployers, PerpetuumException(), if()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SetRobotTint

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Enter(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), Update()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if(), DiscordIntegrationHandler()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcListSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneKillNPlants

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, MassMail, ToSimpleDictionary(), ToDetailedDictionary()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), TrainingRewardRepository(), Perpetuum.Zones.Training.Reward, GetAllRewards()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), CanRefresh(), if(), foreach(), OnOrderTypeFilterChanged()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), DestructionSAP(), OnDead(), if(), GetWinnerCorporationEid()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Perpetuum.Containers.SystemContainers, DefaultSystemContainer, return(), Create()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, if(), foreach(), AddLogEntry(), WriteLog(), ContainerLogger()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), RequestStarterRobot

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), ProximityProbeSetName()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), Perpetuum.RequestHandlers, PollGet, HandleRequest()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, HandleRequest(), if()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), if(), MaxLockedTargetsProperty()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, InactiveAI(), Enter(), ToInactiveAI()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), ToDictionary(), if(), Perpetuum.EntityFramework

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if(), foreach()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), if(), Visit(), foreach(), ItemPriceHelper()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterIsOnline()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), ExtensionFreeAllLockedEpByCommand(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll(), HandleRequest()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers, StackTo

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), if(), WriteHexInteger(), for(), WriteChar()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Perpetuum.Zones.Beams, IBeamService, Clear()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), InvokeAsync(), SoapClient(), GetWebResponse(), if()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnAmountChanged()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Perpetuum.Items, Open(), Gift()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, LogExceptions(), Perpetuum, catch(), if()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, LoadItem(), LoadItemOrThrow(), if(), PerpetuumException()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionGetOptions(), if()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), Perpetuum, GetHashCode(), FromLength(), return()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), IsHostile(), Kill(), IndustrialTurret(), EjectCargo()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials, LoadMaterials()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), if(), OnPropertyChanged(), catch(), foreach()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, CanRefresh(), AutoMarketStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, Translate(), RefreshAsync()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), CharacterSetAvatar, Perpetuum.RequestHandlers.Characters, if()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Account, ForceConfirmEmail(), Perpetuum.Accounting, ToDictionary()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetNote, HandleRequest()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, DetectionModule(), AddProperty()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), switch(), Create(), Modify(), if()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, catch(), SetKeepAlive(), fixed()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), Perpetuum.Modules, AddProperty(), CalculateValue(), TryGetMiningAmmoModifier()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), if(), switch(), CanUse(), PerpetuumException()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, GetDynamicTemplateDefinition(), IsDefinitionDynamic(), OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), if(), TileScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, DirectionalScannerAmmo, if()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnNext(), OnCompleted(), OnDispose()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Stop(), Perpetuum.Host, Update()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), foreach(), if(), catch()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Start(), Update(), Perpetuum.Zones.Movements

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), TotalOut(), OnPropertyChanged(), OnIsLoadingChanged()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), MiningLogHandler(), foreach(), if()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, OnAddItemClick(), AutoMarketTradeListView(), Perpetuum.AdminTool.Views

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), Perpetuum.AdminTool.Export, DeclareIdVar()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, ILogger, Log()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, using()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters, HandleRequest()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetLayerByType(), Terrain, Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), Perpetuum.RequestHandlers.Characters, _characterFactory(), HandleRequest()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), CharacterSetCredit, Perpetuum.RequestHandlers.Characters

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ServerInfoGet()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoSet()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, ExtensionGetAll(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), Node(), if(), catch()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), Perpetuum.AdminTool.Editing, ExecuteAsync()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), IsEnoughCapacity(), if(), GetCapacityInfo()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), CalculateValue(), AddProperty()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawEntriesOnBitmap(), DrawAllTargetsOnZone(), foreach(), if()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetStabilityBonusThresholds

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), return(), GetByLevel(), if()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), EconomyRepository(), if(), using()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, if(), ItemTemplate(), OnBuild(), OnValidate()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners, Scan()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), Perpetuum.Modules, if(), GetModifiers()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), GetArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Repositories

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), ToMaterialType(), Perpetuum.Zones.Terrains.Materials

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeCancel()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Perpetuum.Log, Format()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), if(), MineralExtractor(), for()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), Perpetuum.Selectors, GetNext()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SendProgressToPlayer(), SiegeItem(), if()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationLogHistory, HandleRequest()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, ChannelGlobalMute, HandleRequest()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), CreateUpdatePacket(), Perpetuum.Services.Weather, getWeatherState()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), AddAvailablePointsToDictionary(), Perpetuum.Services.TechTree, GetAvailablePoints()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), foreach(), catch(), if()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock(), VisitLock()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Perpetuum.Network, Post()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), using()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), SendPackets(), Perpetuum.Zones

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters, foreach()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, HandleRequest(), catch(), if()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterTransactionHistory

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), Perpetuum.Zones, GetAlliedTurretsByPlayers(), GetGangMembersByGangId()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), ArgumentOutOfRangeException(), TimeoutException(), catch()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfoFlushCache

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), MailEventReport(), if(), SendWelcomeMail()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations(), HandleRequest()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), for(), catch(), Perpetuum.Services.MissionEngine

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), GetProbability(), OnTargetScanned(), if()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionData()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), GetWithItems(), ContainerHelper(), GetFromStructure()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Stop(), Perpetuum.Zones.Terrains, Factory()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), Format(), Perpetuum.Log.Formatters, DefaultLogEventFormatter

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), SocialGetMyList, Perpetuum.RequestHandlers.Socials

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), if(), OnRepair(), OnAction()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), IsCommandBotPrimaryLock(), CombatDrone(), IsHostile()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), while(), using(), NewItemRepository()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobot(), if(), CheckParentRobotAndThrowIfFailed()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), PerpetuumException()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, foreach(), CreateSparkFromRecord(), Get()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), foreach(), ItemSupply()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, ICorePumpHandler, AddToDictionary(), TransferToConnections()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, GetDecalibration(), IProductionDataAccess

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): Creature.cs, OnUnitTileChanged(), if(), SelectOptimalLockIndustrialTargetFor(), UpdateVisibility()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), ProductionResearchQuery(), Perpetuum.RequestHandlers.Production

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationAlias()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, Perpetuum.Services.Trading, ItemTradeInfoBuilder, GetTradeInfo(), ToDictionary()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, OnAction(), SiegeHackModule()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), GetResearchLevels(), Perpetuum.RequestHandlers.Production

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), EntityEnvironmentDescription(), ConvertTilesToList(), Perpetuum.Zones.Environments

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Perpetuum.Network, Touch(), ConnectionActivity(), IsSilentForLongerThan()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetMyProfile

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetZoneInfo

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetThresholds(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, GetOrThrow(), Build(), Perpetuum.Robots

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, Perpetuum.AdminTool.NewItem, public()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), if(), WriteHarvestLogToSql(), HarvestLogHandler()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, GetTargets(), Perpetuum.Zones.Effects

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), MtProductsModule, Perpetuum.Bootstrapper.Modules

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), WriteLog(), ReturnToHomePosition(), if()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_cache_reload_runs_outside_any_transaction(), Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_recalculation_runs_inside_a_transaction()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Get(), Perpetuum.Tests.Fakes.Sessions, Add(), Contains()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, Get(), Delete(), GetAll(), GetAccessLevel()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), ZoneEnvironmentHandler(), for(), CollectEnvironmentFromPosition()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, IntrusionsModule

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Remove(), Add(), GetEnumerator(), LazyDictionary()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), return(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), if(), Node(), return()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Visit(), Perpetuum.EntityFramework

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory, Create()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, ServerShutDownCancel(), HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, ToXml(), GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry(), ToXml()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, IsMember(), if()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionServerInfo()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), CorporationNameHistory, Perpetuum.RequestHandlers.Corporations

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), IDynamicProperty, Perpetuum.EntityFramework

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), DeliverMissionByTargetList(), if(), foreach()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, Perpetuum.Robots.Fitting, DeleteById()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), LoadChassisBonusesAsync(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters(), HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), using(), Extension(), Perpetuum.RequestHandlers.Extensions

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), if(), GetExpiredVolunteers(), SendVolunteerStatusToMembers()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, return(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Diagonal(), Contains(), Position()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ToDictionary(), ConvertTo(), CorporationApplication()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, switch(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), foreach(), lock(), CleanExpiredThreats()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), if(), foreach()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetHighScores()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityInfo(), HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), Perpetuum.Zones.PBS, PBSEventArgs()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), Perpetuum.Services.TechTree, ToDictionary()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), if(), Perpetuum.Timers, Update()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterListNpcDeath

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), ProductionComponentsList(), Perpetuum.RequestHandlers.Production

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, OnAction(), AddProperty(), AcceptVisitor()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, ICharacterProfileRepository, GetAllByAccount(), Perpetuum.Accounting.Characters

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneDebugLOS

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), foreach(), Perpetuum.Zones.Scanning.Results, Create()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, CalculateValue(), DetectionStrengthProperty(), Perpetuum.Units.UnitProperties

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), LoadAccount(), Perpetuum.RequestHandlers, SignInRequestHandler()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), MissionsModule, Perpetuum.Bootstrapper.Modules

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), PbsModule

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), SendOnlineStateToFriends(), Perpetuum.Services.Social

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), DoSummon(), PBSEgg(), SetStartCore()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Perpetuum.Host.Requests, Request

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig(), HandleRequest()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), if(), Perpetuum.Items.Templates, OnBuild()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, ZoneRemoveObject(), HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, if(), foreach(), GetEnumerator(), NotOfTypeHolder()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, ToDictionary(), AccountTransactionLogEvent()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, MissionReloadCache(), HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), LoadAccount(), Perpetuum.RequestHandlers

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, HandlePBSEvent(), IPBSEventHandler, Perpetuum.Zones.PBS

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, if(), Perpetuum.Services.ProductionEngine, Collect(), Factory()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), PBSDeployer(), Perpetuum.Zones.PBS

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, AmmoProperty(), CalculateValue()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), Perpetuum.Units.UnitProperties, OnAfterPropertyChanging()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, Perpetuum.Units, if()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), Perpetuum.Units, UnitUpdatePacketBuilder()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentList, HandleRequest()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), CharacterProfile, Perpetuum.Accounting.Characters

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, HasFreeSlot(), DeselectCharacter()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode, HandleRequest()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, ZoneGetBuildings, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, StripPartRefKeys(), RawSqlChange(), Build(), Perpetuum.AdminTool.NewRobot

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, GetHashCode(), if(), return()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), return(), Perpetuum

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListRunning()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), OnPropertyChanged(), TryAdd(), if()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailSend

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates, EntityAttributeFlags()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetContainer(), SetCorporation(), SetItem()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), DistortionMultiplier(), Perpetuum.Services.ProductionEngine

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), OnPropertyChanging(), CalculateArmorByPercentage()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetInsurance

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, HighScore(), ToDictionary()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionQueryLineNextRound()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), GetNextPresence(), for(), NotImplementedException()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, Build(), TerrainLockParametersPacketBuilder()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeQuery()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, if(), ConsumeAmmo(), OnAction()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower, FeedWithItems()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, ChannelSetPassword(), HandleRequest()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZonePBSTest

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, GetDictionary(), ICustomDictionary, catch()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadSeasonUsageAsync(), LoadAllPackagesAsync()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage(), ToXml()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), GetDecalibration(), foreach(), ProductionDataAccess()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Remove(), Perpetuum.Collections.Spatial

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadFromClone()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), OnBuild(), Create(), Perpetuum.Items.Templates

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), Perpetuum.Items, InfoProperty()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ProductionItemInfo()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), foreach(), if(), GiveExtensionPointsToAccounts()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate(), BlobEmitterUnit

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Commands(), Perpetuum

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Perpetuum.Services.Sessions, Get(), Contains(), ISessionManager

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, HighScore(), if(), CreateHighScoreFromRecord(), SendHighScoreToPlayer()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Build(), Perpetuum.Builders

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository, GetZoneEffects()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Activate(), Perpetuum.Items

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPrimaryLockedTileOrThrow(), TryGetPlayer(), GetPlayerByCharacterId()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), ContainsZone(), if(), GetZone()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), AccountCreditHandler(), ProcessCreditPayments(), if()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDeselect(), HandleRequest()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetAveragePrices

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), AccountEpForActivityHistory(), Perpetuum.RequestHandlers

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), Perpetuum.Zones.Terrains, if(), OnUpdating()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), Perpetuum.Log.Loggers, Log(), BufferedLogger()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountGetTransactionHistory()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, ILayerAction, Execute(), Perpetuum.Zones.Terrains

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailList

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, LongIDGenerator

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), Update(), AnonymousState(), Exit()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), IsHostile(), LockHostile(), Turret()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessReceivedRawData(), for(), OnProcessOutputPacketData(), Perpetuum.Network

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), GetResearchLevel(), if(), foreach()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh(), EconomyMoneySupplyViewModel()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture(), Dispose()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, AllianceGetDefaults(), HandleRequest()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, using()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), AlarmStart, Perpetuum.RequestHandlers.Zone

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest_old(), HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, RechargeCore(), ICoreRecharger

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningCycleTimeModifierProperty(), MiningAmmo(), MiningAmmoModifier()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, HandleRequest(), NewsCategory()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), Perpetuum.Data, catch(), OnCommited()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), foreach(), if(), OnRemoved()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ToString(), ProductionRefreshInfo

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Upsert(), Perpetuum.Services.EventServices

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): MappingException.cs, if(), ArgumentNullException(), Open.Nat.Exceptions, GetObjectData()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), DeleteById(), CreateRobotFittingPresetFromRecord(), Get()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfo, HandleRequest()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword(), HandleRequest()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo(), IsDefinitionMatching()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionLearntList, HandleRequest()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), PerpetuumException(), VolunteerCEORepository(), GetAll()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ReloadStandingForCharacter()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), Perpetuum, if()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool(), CreateAndAddFlock()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), ContainerAccessChecker(), Visit(), if()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), Perpetuum.Zones.NpcSystem, if()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Perpetuum.Log.Loggers, Log()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine, WriteRobotPrices()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), RemoteControlledDroneBehavior(), NeutralBehavior(), Behavior()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), foreach(), if(), TransferCredit()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), StandingLogEntry, Perpetuum.Services.Standing

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), SetWithAbsoluteExpiration(), Set(), if()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), OnPropertyChanging(), Perpetuum.EntityFramework, Clear()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), ToInsertString(), Remove(), Perpetuum

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), SendStateToClient(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Perpetuum.Services.RiftSystem, Update()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, Perpetuum.Services.Sessions, if(), ClearForAccount()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, IConverter, Perpetuum.Converters, Convert()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, EpForActivityLogEvent(), Perpetuum.Accounting, ToDictionary()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, Create(), _onCompleted(), _onRollback(), AnonymousEnlistmentNotification()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems(), foreach(), GenerateLoot()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GetNonPersistentArtifactIds(), foreach(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, Perpetuum.Zones.Environments, ToDictionary()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), Perpetuum.Services.EventServices.EventMessages, EventMessageSimple()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), DoNextRound(), Perpetuum.Services.ProductionEngine

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, ChannelSetTopic(), HandleRequest()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), AttackHostile(), ToInactiveAI(), Exit()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), AddProperty(), MissileWeaponModule(), if()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), FleeAI(), if(), StartRetreatPath()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages, ToString()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), CharactersOnline(), Perpetuum.RequestHandlers.AdminTools

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), ChannelTypesModule, Perpetuum.Bootstrapper.Modules

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), NotifyClient(), foreach(), SetPauseInFacility()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, if(), GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, HandleRequest(), TeleportList(), Perpetuum.RequestHandlers

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), OnApplyingEffect(), SetupEffect(), if()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, ChannelKick(), HandleRequest()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, GetRandom(), Add()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListApplications

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEffects()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), Perpetuum.Services.Insurance, InsurancePrice

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), while(), if(), Perpetuum.AdminTool.Entities

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), ComputeChanges(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), return(), EndMassProduction(), foreach()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), CharacterDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), Perpetuum, return()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), for(), if(), DrawRamp()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, ToDictionary(), Perpetuum.Services.TechTree

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportToZoneObject

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportQueryWorldChannels

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Perpetuum.Items, Activate()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, PropertyModifierCollection(), Combine()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), ReprocessSessionMember(), foreach()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), Update(), TimedProcess()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), OnThreatUpdated(), Hostile()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), SetGroundTypeWithCircle(), if()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), RobotTemplateUpdate(), PerpetuumException()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), OnUnitVisibilityUpdated(), UpdateUnitVisibility()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), NpcStateAnnouncer(), WriteNPCStateAnnouncerLog()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), SendMessageToAll(), if()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), if(), foreach()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), catch(), OnIsLoadingChanged()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), return(), ItemHelper()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), if(), SetupEffect()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, if(), BaseReown(), ReownDefaultStructure()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline, HandleRequest()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), if(), OnError()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), CollectProductionComponents(), Visit()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, TryGetOptionalPropertiesForLooting(), Perpetuum.Units, WriteToStream()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), ToString(), Equals()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), if(), Perpetuum.Modules.ModuleProperties

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), SetAmmo(), if()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), Perpetuum.Services.ExtensionService, foreach()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageRepository(), PackageUsageRow()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), EXISTS(), new()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), IndustrialTarget(), OnIndustrialValueUpdated()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, Perpetuum.EntityFramework, IEntityFactory

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), Equals(), if()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), Coin(), CreateUniversalCoin()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeLeg_Click(), if(), PickAttributeInventory_Click()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), AddProperty(), ConfirmRetreat()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), if(), PerpetuumException()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), OnFlushing(), Flush()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), foreach(), if()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), if(), WallBuilderModule()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), Create(), if()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), WriteLog(), RetreatCombatDroneAI()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), while(), NewRobotRepository()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), foreach(), if()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), CreateBeam(), ConstructionModule()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, foreach(), CustomDictionary(), if()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), WeatherInfo(), if()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), if(), Multiply()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), IsPassed(), action()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), PerpetuumException(), using()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), foreach(), if()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), if(), EnvironmentalEffectHandler()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), WriteLog(), if()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), if(), RoamingState()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), Enlist(), if()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), if(), catch()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, if(), Clear(), while()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), if(), Perpetuum.RequestHandlers

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Start(), Perpetuum.Zones.Movements

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), if(), CharacterSocial()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, if(), foreach(), while()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), if(), Perpetuum.Zones.Teleporting

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), CharacterCreate(), PerpetuumException()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Perpetuum.Items, Dispose()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), if(), RobotTemplate()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), Equals(), if()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), TerraformableAltitude(), BarrierInfo()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), PBSReactor(), AddReactorInfo()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), TranslationStore(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), RandomIDGenerator, Perpetuum.EntityFramework

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CanDeploy(), CreateDeployableItem()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange(), OnSpawned()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), foreach(), if()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), NullGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, catch(), Perpetuum.Tests.Integration.Infrastructure, TryLoad()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, HandleRequest(), Perpetuum.RequestHandlers

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), GetAffectedTargetsRecursively(), ScorcherModule()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), if(), SilentFor()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), if(), catch()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), ToDictionary(), DynamicCalibrationProgram()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), RandomWalkableAroundPositionFinder(), for()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), StationaryIdleAI(), if()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), Visit(), TradeItem()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), UpdateStatus(), if()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), FlockRepository(), while()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), if(), PickCalibrationAttribute_Click()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), Visit(), if()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), GenxyString(), if()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), if(), return()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), if(), HarvestingAmountModifierProperty()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), GetAll(), if()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects, if()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), TechTreeUnlock(), PerpetuumException()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), if(), CorePumpHandler()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), WriteLog(), if()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, Perpetuum.Units, CoreRecharger

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2722 - "Entity (Community 2722)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2723 - "Entity (Community 2723)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2727 - "Entity (Community 2727)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs, Perpetuum.Services.Channels

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, Perpetuum.Services.Mail, MailFolder.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2647 - "File (Community 2647)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2743 - "Entity (Community 2743)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2737 - "Entity (Community 2737)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2736 - "Entity (Community 2736)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2734 - "Entity (Community 2734)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): Open.Nat, PortMapper.cs, PortMapper.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, UpnpConstants.cs, Open.Nat.Upnp

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2753 - "Entity (Community 2753)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2756 - "Entity (Community 2756)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2746 - "Entity (Community 2746)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2750 - "Entity (Community 2750)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2745 - "Entity (Community 2745)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2748 - "Entity (Community 2748)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2752 - "Entity (Community 2752)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2754 - "Entity (Community 2754)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2757 - "Entity (Community 2757)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2758 - "Entity (Community 2758)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2749 - "Entity (Community 2749)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2755 - "Entity (Community 2755)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2759 - "Entity (Community 2759)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2760 - "Entity (Community 2760)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2751 - "Entity (Community 2751)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2747 - "Entity (Community 2747)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

