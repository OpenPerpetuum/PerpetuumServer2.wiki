# Graph Report - src  (2026-09-28)

## Summary
- 20730 nodes · 35015 edges · 2736 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `SeasonRepository` - 3 edges
2. `ILootItemRepository` - 3 edges
3. `EquipmentSetRepository` - 3 edges
4. `PackItems` - 3 edges
5. `RelocateItems` - 3 edges
6. `SetItemName` - 3 edges
7. `UnstackAmount` - 3 edges
8. `TrashItems` - 3 edges
9. `EquipModule` - 3 edges
10. `ChangeAmmo` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, GetWeather(), GetRoamingMode(), ListAllPlayersInZone(), JumpTo(), Perpetuum.Services.Channels.ChatCommands, MovePlayer(), ZoneClearLayer() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnEffectChanged(), OnDead(), OnDamageTaken(), KillDetectorHelper(), Kill(), IsInRangeOf3D() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteTargetOrder(), WriteAllTargetsToSql(), WriteSuccessLogAllTargets(), ToDictionary(), SpawnRewardItems(), SetIssuerCorporationAndAllianceByLocation(), SetIssuerCorporationAndAllianceByConfigMission() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, TransferCredit(), ToString(), TechTreeNodeUnlocked(), SetAllExtensionLevel(), SubtractFromWallet(), ReloadContainerOnZone(), ReferenceEquals() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, CamouflageBonus(), CalculateTokensDrop(), ApplyTeleportSicknessEffect(), ApplyInvulnerableEffect(), AcceptVisitor(), GetPropertyModifier(), FullArmorRepair() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionStructureTarget(), MassproduceRandomTarget(), LookUpSecondaryDefinitionOrSelectItem(), LootRandomTarget(), LookupPrimaryDefinitionOrSetFromPools() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteValueToDb(), SetName(), SetMemberRole(), SetColor(), if(), HasRole() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, AddLoots(), Add(), AddLoot(), AcceptVisitor(), IsFieldContainer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, SwitchEventInfo(), SummonEggEventInfo(), SummonNpcEggZoneTarget(), ScanContainerEventInfo(), ReachPositionZoneTarget(), ReachPositionEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), switch(), ReadValueAsString(), return(), ReadPoint(), ReadLongArray() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetTransactionHistory(), GetSumExtensionPointsSpent(), GetSumExtensionPointsSpentByCharacter(), GetPenaltyPointsSum(), GetLockedEpByAccount(), GetLockedEpByCharacters() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, switch(), Stop(), Start(), LogoutPlayer(), lock(), HandleUseItem(), HandleSetPrimaryLock() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, SummonNpcEggMissionTarget(), SubmitItemRandomTarget(), ReachPositionMissionTarget(), RandomPointMissionTarget(), PrototypeMissionTarget(), KillDefinitionMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnershipInfo(), GetMessageChangeLog(), GetOwnerRefundMultiplier(), SetDefenseStandingLimit(), SAPInfo(), SelectNextIntrusionStartTime(), ApplyEffect() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, PBSFlattenTerrain(), PBSConnection(), OnPBSObjectDeployed(), GetLootFromCapsule(), GetFullLootFromBase(), CollectFacilityNodeLevelFromInComingConnections(), CheckWallPlantingAndThrow() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetPossibleStructureTargets(), GetPossibleMissionSpots(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), ResolveGenericLocation(), ProcessSecondaryQuantity(), RandomMissionTarget() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PrepareResearchKitMerge(), Perpetuum.Services.ProductionEngine, PerpetuumException(), GetFacilityInfo(), GetAdditiveComponentForPoints(), GetAdditiveComponentForTime() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, ICorporationManager, GetLeaveTime(), GetYellowPages(), IsInJoinOrLeave(), InviteCycle(), InitCorporationLeave() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, GetRunningProduction(), GetProductionsByFacilityAndCharacterToDictionary(), GetProductionDescription(), LineStartInMill(), LineQuery(), IsUpdateRunning(), return() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_PopNpc(), AdvanceTarget_MineralDrilled(), AdvanceTarget_MineralHarvested(), AdvanceTarget_MassProduce(), WriteSuccessInfo(), WriteMissionTargetToSql(), ToString() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, NormalState(), ModifyReinforceEnd(), LogWrite(), IReinforceState, VulnerableState(), WriteLog() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, CreateLocationsDictionary(), catch(), CreateLocationInfo(), TryGetMissionById(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TryGetAgent(), return() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_reach_position(), Visit_MissionTarget_prototype(), Visit_MissionTarget_pop_npc(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_lock_unit(), Visit_MissionTarget_RND_massproduce() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, ToDictionary(), SetTax(), StoreTax(), PrepareItemForSale(), PerpetuumException(), Perpetuum.Services.MarketEngine, GetMaxBuyOrderCount() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, GetOwnerRefundMultiplier(), GetDebugInfo(), GetNetworkNodeRange(), GenerateTerritoryDictionary(), DoExplosion(), foreach() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, OnError(), ModuleState(), OnAction(), Update(), using(), UnloadAmmo() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, ToVector2(), TotalDistance3D(), ToString(), ToPointF(), RotateAroundOrigo(), RotateCWWithTurns(), RotateCCWWithTurns() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, InitSearchOrigin(), if(), GetFinalReward(), foreach(), SnapPopNpcTargetsToPreviousStructures(), SetSuccessToMissionLog(), SendZoneAdvanceGroupOrder() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotInventory(), VisitRobotComponents(), VisitModules(), UseItem(), Perpetuum.Robots, Robot(), ToDictionary() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnCharacterSelected(), ISession, OnCharacterDeselected(), RsaKeyReceived(), PerpetuumException(), OnRsaKeyReceived() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetDateTime(), GetChars(), GetDataTypeName(), GetData(), GetName(), GetOrdinal() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, DebugInfo(), foreach(), DeleteConnectionFromDb(), GetOutConnectionsMax(), GetConnectionByObject(), GetConnections() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreatePlantsMap(), CreateNewFlagsMap(), CreateNPCMap(), CreateMineralsToNormalizedBitmap(), CreateMineralBitmaps(), CreateIslandMaskMap(), CreateDecorBlockingMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, ResolveLocation(), PostLoadedAsConfigTarget(), ResolveLinks(), CopyMyPrimaryDefinitionToTarget(), AcceptVisitor(), AddParametersToArchive(), IsTargetNameTaken() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, RedeliverLeaderboardRewards(), ProcessSeasonEnd(), RecordActivity(), DeliverLeaderboardReward(), DailyPool(), catch() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicCorporationHangarStorage(), GetPublicContainerWithItems(), if(), CreateStarterRobotForCharacter(), DockIn(), DockingBase() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetCalibrationTemplateDefinition(), ExtractCalibrationProgram(), Factory(), DeleteById(), PerpetuumException(), LoadById(), Perpetuum.Services.ProductionEngine (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, ShouldFlee(), switch(), SetGroup(), HasFriendsNeedingSupport(), GetLockByPosition(), GetSupportCandidates(), CanAddThreatTo() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): Mill.cs, RealMaxSlotsPerCharacter(), QueryMaterialAndTime(), PerpetuumException(), TryNextRound(), using(), GetTimeExtensionBonus(), GetSlotExtensionBonus() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, AcceptVisitor(), DespawningTargettedPortal(), IDespawningPortal, IConfigurablePortal, UseItem(), TryActivate() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, SetSeasonActive(), TryMarkIntroMailSent(), GetActivityRates(), foreach(), EXISTS(), HasFutureClone(), GetSetMemberDefinitions() (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InsertDockingRightsLog(), InformAllPlayers(), InitStabilityListener(), InformPlayersOnZone(), OnIntrusionSiteInfoUpdated(), InsertIntrusionEffectLog(), InsertIntrusionLog() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendArea(), Peek(), fixed(), AtEnd(), Position(), PeekInt(), PeekLong() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, LoadIsOnTrainingZone(), IsOnTrainingZone(), GetTimeExtensionBonus(), GetStandingOfOwnerToCharacter(), GetShortenedProductionTime(), GetSlotExtensionBonus(), OnLoadFromDb() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, PostCoreSubtract(), RefreshInfo(), SendMessageToProductionEngineOnConnection(), EnergyStateFactory(), DisableFacility(), CreateWarmUpEnergyState() (+21 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, WHERE(), TryDeliverPossibleTransportAssignments(), TransportAssignmentHistory(), SubmitTransportAssignment(), GetMaxOwnedAssignments(), GetByContainer(), GetCountInfo() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, IMarketOrderRepository, GetOrdersToCleanup(), GetOrdersOnCorporationLeave(), if(), values(), Update() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, SpawnItemMissionTarget(), ScanMineralMissionTarget(), ScanUnitMissionTarget(), UseSwitchMissionTarget(), SummonNpcEggMissionTarget(), TeleportMissionTarget() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, Perpetuum.Zones.Locking, OnLockError(), OnLockStateChanged(), OnOwnerPropertyChanged(), if(), IsLocked() (+20 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, Init(), HasAccess(), ICharactersRegistered, GetThis(), GetProximityCheckInterval(), GetNoticedUnits(), GetProbeRegistrationInfo() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TryCollectCoreConsumption(), SetReinforceOffset(), TakeOver(), IPBSUsesCore, IPBSReinforceHandler, IPBSObject (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvancedAsync(), MissionTargetAdvanced(), MissionTargetAdvanceById(), MissionTargetAdvanceByType(), switch(), WasProgress() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleClientUpdate(), catch(), Disconnect(), HandleAuth(), using(), Update(), UpdateLogout() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, PayOut(), Leave(), OnMemberRemoved(), Transfer(), CanDeleteVote(), CanSetVoteTopic(), CanStartVote() (+19 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, foreach(), GetAmountByType(), GenerateResultFromDocuments(), OnCorporationLeave(), GetViewerByDocumentId(), if() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, DiscordPinnableMessage(), DiscordPayload, DeleteChannel(), CreateChannel(), SetMemberRole(), SessionOnCharacterDeselected(), SessionOnCharacterSelected() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, IBulletinHandler, GetEntryOwner(), GetBulletinList(), GetNewBulletinEntries(), PerpetuumException(), if() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CalculateMaterialMultiplier(), CalculatePrototypePrice(), if(), GetMaterialExtensionBonus(), GetSlotExtensionBonus(), GetTimeExtensionBonus() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), TraverseForStructureRootEid(), IsLogSkipped(), GetItemOrThrow(), IsLogging(), GetItemByDefinition(), CheckAccessAndThrowIfFailed() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCorporation(), Get(), GetCacheKey(), Equals(), GetExtensionBonus(), GetCurrentDockingBase(), GetCurrentZone() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertLongArray(), ConvertGenxyString(), ConvertIntList(), CreateDoubleConverter(), ConvertStringArray(), ConvertULong(), GenxyConverter() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnCharacterDeselected(), OnConnectionAccepted(), OnGangCreate(), Start(), RemoveUnit(), SetGang(), Update() (+18 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromSecondaryLink(), TryCopyQuantityFromPrimaryLink(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetSecondaryDefinitionFromMissionItemsPool(), SetTargetPosition_RandomTarget(), ScalePrimaryQuantityByType(), ScaleNpcAmount() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetWinnerCorporationEid(), GetPlayerTopScores(), GetPlayersWithScore(), GetWinnerCorporation(), AddToZone(), AcceptVisitor(), AppendPlayerTopScoresToPacket() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, SetMaxHealth(), Save(), RemoveChild(), RebuildTree(), OnLoadFromDb(), Perpetuum.EntityFramework, OnUpdateToDb() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, OnRespawn(), OnDamageTaken(), OnDeAggro(), OnDeath(), OnAggro(), CommunicateAggression() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, CalculateDurationSeconds(), CreateProductionInProgressFromRecord(), cast(), InsertProductionInProgess(), GetRunningProductionsByFacilityAndCharacter(), GetResultingAmount(), HasAccess() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, RawSqlChange(), RemoveObjectiveRow(), RemoveTierRow(), RemoveLeaderboardRow(), TryParseHHmm(), OnRecurrenceGapDaysChanged(), OnStartTimeChanged() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, OnObjectiveFilterChanged(), ExportAsync(), OnIsExportingChanged(), LoadAsync(), RemoveObjective(), RemoveLeaderboardReward(), QueueSaveTier() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, SetSpeedHigh(), ProcessPlants(), ScanZone(), ResetState(), Perpetuum.Zones.Terrains.Materials.Plants, IPlantHandler (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnConnectionCreated(), GetDebugInfo(), if(), ModifyConstructionLevel(), SendNodeUpdate(), OnUpdate() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfZero_int_throws_on_zero(), ThrowIfZero_double_rejects_values_within_epsilon_of_zero(), ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfZero_int_passes_on_non_zero(), ThrowIfNullOrEmpty_rejects_null_and_empty(), ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SetPrimaryUpdateDelay(), SelectPrimaryTarget(), SetPrimaryDwellTime(), SetLock(), EjectCargo(), BuildPath() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, TryCreateMission(), RunningMissionsCount(), RunningMissionList(), StartMission(), Initialize(), GetMissionCountData(), GetMissionInProgressCollector() (+16 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, SignalParticipationByLocking(), ResetMissionHandler(), MissionNew(), MissionUpdateOnTileChange(), Perpetuum.Services.MissionEngine, Update(), SubmitItemToKiosk() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SetSpawnDelay(), SpawnFlocks(), SpawnState(), IsValidSpawnPosition(), IsDeadAndExiting() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, foreach(), FillModuleActivators(), FindNewAttackPositionAsync(), FindNewAttackPosition(), Update(), SelectPrimaryTarget(), SetPrimaryDwellTime() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteHandler, VoteCount(), Vote(), VoteEntry, IVoteHandler, GetVotesByGroup() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, OnAction(), GetDamageBuilder(), if(), ModuleAction(), DealDamageToPosition(), GenerateHeat() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetAllChannels(), Announcement(), DeleteChannel(), CreateChannel(), IChannelManager, GetChannelByName() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, IsAnySpotWithin(), IsKeepDistance(), InitPoints(), if(), while(), SendDrawFunctionFinished() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Update(), UpdateAllProperties(), UpdateRelatedProperties(), EquipModuleOrThrow(), GetOrThrow(), GetModule(), CheckUniqueModule() (+15 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, GetAdditiveComponentForTime(), GetAdditiveComponent(), EndProduction(), CreateWithRandomEID(), RemoveStorage(), OnDeleteFromDb(), RealMaxSlotsPerCharacter() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, GetNearestMineralPosition(), GetHashCode(), GetMaxAmount(), for(), SetValue(), Update() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, OnLayerAreaUpdated(), OnLayerUpdated(), Notify(), OnAreaUpdated(), CreateUpdatePacket(), AreaUpdateInfo() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, AddInsurance(), CheckInsuranceOnDeath(), select(), SendEmptyCorporationInsuranceList(), LoadInsurancePrices(), IsItemInsuredByCharacter(), InsuranceList() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFromRunningProductions(), CancelProduction(), AddToRunningProductions(), AddFacilityToCache(), catch(), ForceEndProduction(), EmptyNextRoundProduction() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, AcceptVisitor(), GetCorporation(), Contains(), CorporateHangar, Create(), CollectHangarRent(), catch() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): Player.cs, AddInCombatWith(), ApplySyndicateAreaEffect(), ApplyPvPEffect(), ApplyEffect(), ApplyHighwayEffect(), ApplySelfTeleportEnablerEffect(), SendError() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, OnAction(), InitState(), LOSCheckAndCreateBeam(), LockChangedHandler(), SendAmmoUpdatePacketToPlayer(), Perpetuum.Modules, OnUpdateProperty() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, using(), ReadAllText(), ToString(), ReadAllLines(), Exists(), AppendAllText() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnUpdate(), OnOnlineStatusChanged(), OnInsertToDb(), OnEnterZone(), PostCoreSubtract(), OnWarmUpCycle(), PBSEffectNode() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, in(), HandleGetWorldAveragePriceByTrades(), if(), HandleInsertAveragePrice(), select(), InsertAveragePrice() (+14 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, AddNewMissionInProgress(), AddMissionInProgress(), GetOrAddBonusCollector(), catch(), foreach(), CheckBonusExpire(), using() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): Item.cs, while(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), AcceptVisitor(), BuildPropertiesDictionary(), AddProperty(), UnstackAll(), StackToOrThrow() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EconomyMarketHealthRepository(), CommitAsync(), EconomyInsuranceRepository(), ClearChanges(), SeasonRepository(), Perpetuum.AdminTool.ViewModels, AutoMarketRepository() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, CalculateReward(), Visit_MissionTarget_RND_drill_mineral(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget(), PerpetuumException(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_pop_npc() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, CreateWarmUpEnergyState(), AddToDictionary(), CreateActiveEnergyState(), CoreStateBase(), IEnergyStateFactory, GetCycleTimeMs(), IEnergyState (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, CountPlantsInArea(), action(), BuildLayerUpdatePacket(), areaAction(), GetAvailablePlantTypes(), ForEachAll(), GetAvailableMineralTypes() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SendPacketToWitnessPlayers(), IsPlayer(), Perpetuum.Units, KillAll(), TryGetConstructionRadius(), SpreadAssistThreatToNpcs(), GetTransmitRadius() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, ModifyConstructionLevel(), IsConstructionUp(), lock(), IsNodeOrphaned(), GetUpdateDictionary(), DropLootToZone(), Factory() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, PerpetuumException(), InitMissionResolveInfos(), MissionDataCache(), InitPossibleMinerals(), SetTriggeredMissions(), switch(), InitArtifactInfos() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddTiersAsync(), AddPackageItemsMergeAsync(), AddSeasonMergeAsync(), AddPackagesMergeAsync(), CollectSetMemberDefsAsync(), ExportAsync() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetEpForActivityHistory(), FreeLockedEp(), GetEPData(), GetActiveCharactersCount(), Perpetuum.Accounting, LogTransaction() (+13 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, OnEnterZone(), ModifyConstructionLevel(), LockHostile(), OnDead(), GetDebugInfo(), GetCoreMinimumFromModules(), DoExplosion() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, ToDictionary(), RemoveMember(), foreach(), Perpetuum.Services.Channels, IsOnline(), switch(), SetMember() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, FillModuleActivators(), Enter(), return(), ReturnToHomePosition(), ToAttackCombatDroneAI(), SelectPrimaryTarget(), UpdateHostile() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), SubscribeLockEvents(), ResetLocks(), IsInLockingRange(), Perpetuum.Robots, IsLocked() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, using(), GenerateMissionAtLocationReport(), FindIndustrialMissionGuidWithConditions(), ForEachTargetDoSomethingByType(), FindMissionOwnerByGuid(), MissionAdvanceDockInTarget(), Init() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, PayCollateralToPrincipal(), GiveToVolunteer(), InsertToDb(), GiveUpAssignment(), return(), Perpetuum.Services.MissionEngine.TransportAssignments, RetrieveToBasePublicContainer() (+12 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckContainerType(), CheckActiveModules(), CheckCombatState(), CheckContainer(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, LoadDefaultMarketsToDictionary(), if(), Init(), InsertGammaPlasmaOrders(), GetMaxReactorPlasmaPrice(), CreatePlasmaBuyOrdersOnExistingGammaBases() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, DropLootToZoneFromBaseItems(), foreach(), GetCapsuleDefinitionByPBSObjectDefinition(), for(), while(), WritePBSLog(), WaitForLootGenerator() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, PBSActiveObjectAction(), OnEnterZone(), OnOnlineStatusChanged(), OnUpdate(), AcceptVisitor(), CreateWarmUpEnergyState(), CreateActiveEnergyState() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendPacketToLooters(), SendLootListToLooters(), PutLoots(), PinCodePacketBuilder(), HasAccess() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, if(), GetMembers(), HasRole(), GetOnlineMembers(), ToString(), SetMember() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), UnpackMany(), Unpack(), StackMany(), Repair(), Perpetuum.Items (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, if(), GetSteamIdAsString(), HasSteamApp(), GetSteamId(), DateTime(), UnixTimeStampToDateTime() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, OnRemoteChannelDeactivated(), HasFreeBandwidthFor(), GetRemoteChannelByUnit(), if(), GetRemoteChannelByEid(), CloseAllChannels() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetPlantInfo(), foreach(), GetBlockInfo(), GetNewPlantRule(), CheckKillDistance(), action(), return() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): Mission.cs, GetTypeRelatedExtensionBonus(), GetHitMitigationBonus(), GetPossibleSuccessorMissionIds(), GetMissionAverageSeconds(), Perpetuum.Services.MissionEngine.Missions, RandomMission(), MatchStandingToLevel() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, AddProperty(), AcceptVisitor(), DoHarvesting(), catch(), CreateBeam(), ConsumeAmmo() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToClient(), SendToAll(), SendToCharacters(), SendToCharacter(), SendByCorporationRole(), MessageSender() (+11 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnHelper(), UnitDespawnerCanApplyEffect(), TryReApplyDespawnEffect(), ToString(), RemoveDespawnEffect(), UnitDespawnStrategy() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, LoadMineralNodes(), MineralLayer(), MineralNode(), IsNPCSpawningOre(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), OnNodeDecrease() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddDefinitionConfigAsync(), AddBeamAssignmentAsync(), AddComponentsAsync(), AddAggregateValuesAsync(), if(), AddTechTreeNodePricesAsync() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Perpetuum, FromRequest(), SetExtraInfo(), Send(), extraInfoBuilder(), Build(), BuildData() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, Log(), IsInSameGang(), IZoneMissionTarget, IsZoneOrPositionValid(), AddToDictionary(), AddDirectPresenceToPosition(), SpawnNpcOnSuccess() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), UpdateVisibility(), UpdateUnitVisibility(), ShouldFlee(), Tag(), return(), GetTagger() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), ILootItemRepository, IsEmpty(), DeleteAll(), Delete() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), switch(), WriteNPCStateAnnouncerLog(), SapStateAnnouncer(), if(), IsUpdatable() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, SetPlant(), PlantInfo, return(), SetGroundType(), GetHealthRatio(), ClearGroundType() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, ResetSpawnTimer(), IsSpawned(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetId(), foreach() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapDefinition(), StabilityAffectingEvent, WithOutpost(), WithPoints(), WithOverrideRelations(), WithWinnerCorp() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Perpetuum.Services.MissionEngine.MissionBonusObjects, Init(), MissionBonus(), if(), Timeout(), SaveToDb() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, WriteLog(), Update(), RunModules(), ToAggressorAI(), return(), ToEscortIndustrialDroneAI() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, UpdatePlayerState(), transaction(), using(), if(), DoDespawnAction(), ApplyDespawn() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, WriteAllBytesAndMD5(), ReadAllLines(), ReadAllText(), WriteAllBytes(), Exists(), AppendAllText() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, CanSave(), BuildRobotItems(), Cancel(), BuildSummary(), OnCloneChassisChanged(), LoadCloneAsync(), NewRobotDialogViewModel() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), OnPreviewKeyDown(), InitializeComponent(), Close(), NewRobotDialog(), PickCalibrationAttribute_Click() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToInt(), while(), unchecked(), ToByte(), RotateRight(), ToBool(), SplitIntoChunks() (+10 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, InsertProductionComponentsForRobotComponent(), InsertComponentToSql(), GetComponentAmountFromSql(), FindResearchKitDefinitionByLevel(), DeleteComponentFromSql(), CheckReprocessCondition(), SearchForAvailableComponents() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, using(), UseLotteryItem(), HandleEPBoost(), HandleCalibrationTemplateItem(), LogRandomItemCreated(), LogActivation() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItem(), GetByDefinition(), if(), IsEmpty(), Update() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, RunModules(), IsValidSupportPosition(), Perpetuum.Zones.NpcSystem.AI, HasScreeningFriendly(), Update(), for(), FindNewSupportPositionAsync() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TranslatedName(), Perpetuum.AdminTool.ViewModels, RemoveRow(), OpenNewRobotDialogAsync(), TryAddNew(), EntitiesViewModel(), ExportEntityAsync() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetFirstLevelChildrenByCategoryflags(), GetChildrenCount(), GetFirstLevelChildren_(), GetChildByDefinition(), Load(), IEntityRepository (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Container.cs, foreach(), GetItem(), GetItems(), if(), AddLogEntry(), AddItem(), return() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), OnAction(), Perpetuum.Modules, RemoteControllerModule(), UseRemoteChannel(), InitBandwidthHandler() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, CalculateSlopeByAltitude(), CalculateBufferOffset(), VisitLevelTerraformingOperation(), VisitSingleTileTerraformingOperation(), while(), Perpetuum.Zones.Terrains.Terraforming.Operations, GetSlopeFromBuffer() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, HasPath(), foreach(), for(), GetNeighbors(), ToString(), Node() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, StringFormatMethodAttribute(), PublicAPIAttribute(), Perpetuum, UsedImplicitlyAttribute(), PathReferenceAttribute(), LocalizationRequiredAttribute() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, if(), GetRepairPrice(), GetMaterialExtensionBonus(), GetRepairRatio(), GetDockingBase(), foreach() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, if(), foreach(), MissionRewardCalculator(), Init(), VisitMission(), Perpetuum.Services.MissionEngine.Missions (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, CoreUseHandler(), AcceptVisitor(), ActiveCycleWork(), ToActiveState(), OnUpdate(), OnWarmUpCycle(), PostCoreSubtract() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), RecordWeeklyRawMatPurchase(), return(), SeasonActivityEvent(), MarketTaxHelper(), InsertVendorSellOrder(), IsPlayerControlledMarketTax() (+9 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionStructureTarget(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, IsDeleteAllowed(), GetAssignmentInfo(), ClearAssignmentId(), CheckSubmitConditionsAndThrowIfFailed(), GetItems(), AddItem(), AcceptVisitor() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, OnCreateTerraformProject(), IsRegistered(), GetRegisteredDictionary(), OnCreate(), GetRegisteredMembers(), SetBody(), ReadBody() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), if(), Create(), LootItemBuilder(), Build() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, ZoneRelicManager(), Start(), Stop(), Update(), FindRelicPosition(), for() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CheckMessage(), FindSpawnPosition(), ComputeFieldPercentConsumed(), ExpireWave(), CleanupAllAttackers(), GetNextWave() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo(), LoadIntrusionLootInfos(), LoadFlockLootInfosFromDb(), LoadNpcLootInfosFromDb(), GetFlockLootInfos() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, using(), Save(), OnUpdate(), SetTurretType(), Perpetuum.Zones.RemoteControl, foreach() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout(), ReferenceEquals(), RemoveExpiredOrphansFromZone(), RemoveFromZone(), PlayerTimeout(), if() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, MissionProcessor(), FindMissionInProgress(), if(), catch(), AbortMissionByRequest(), ServerAddsParticipant() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Update(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectSupplier, OnUpdate(), CollectCoreConsumption(), CleanUpState() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawNpcPresencesOnGraphic(), CreatePlantMap(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic(), CreateMissionMapByLevels(), CreateAndSave(), CreateAltitudeBitmap() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetAmountByType(), GetMissionSpotsFromUnitsOnZone(), GetStaticObjectsFromZone(), GetTerminalSpotsFromZone(), FromRecord(), CountSelectableByType(), CreateFromSpot() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), Extract(), OnAction(), GenerateHeat(), AcceptVisitor(), ConsumeAmmo(), AddProperty() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), ToDictionary(), switch(), ToString(), RemoveAllMembersFromZone(), SpawnAllMembers(), OnMemberDead() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), ToDictionary(), Cancel(), if(), GetBaseEid(), GetMarket() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, OnGathererMaterial(), if(), LargeDrillerModule(), GenerateHeat(), Perpetuum.Modules, using() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, if(), DynamicPresenceExtended(), foreach(), ExpiringPresence(), RemoveFlock(), ResetDynamicDespawnTimer() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, DamageWall(), CleanPlantOnTile(), Check(), RenewMaterial(), SetPlantInfo(), SetBlockInfo(), NatureCube() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), NextTimeSpan(), return(), Perpetuum, NextLong(), NextDouble() (+8 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), EntityRepository(), if(), LoadStatsAsync(), LoadAsync(), Load() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, OnError(), if(), OnAction(), ConsumeAmmo(), BlobEmissionRadiusProperty(), AddProperty() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, Perpetuum.AdminTool.Seasons, BuildUpsertActivityRate(), BuildUpdateTier(), BuildDeactivate(), BuildDeleteObjective(), BuildDeleteTier(), BuildInsert() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Update(), Stop(), while(), PBSFacilityConnected(), GetFacilityAndCheckDocking(), AddPBSBase() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetSpark(), GetActiveSparkId(), DeactivateSpark(), ConvertCharacterWizardSparkIdToSpark(), switch(), SendSparksList(), UnlockedSpark() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, while(), using(), foreach(), CheckOneTileBySlope(), CalculateSlopeByAltitude(), for() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), SetDespawnTime(), SetCooldownInterval(), CheckDeploymentAndThrow(), AcceptVisitor(), ApplyEffect() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, ResolvePresenceName(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), ReloadAsync(), ResolveEntityName(), OnRowPropertyChanged(), MatchesFilter() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Absent_or_blank_input_reports_nothing(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_reported_keyword_can_be_found_in_the_original_string(), A_string_the_driver_accepts_reports_nothing(), Perpetuum.Tests.Unit, Every_rejected_keyword_is_reported_in_one_pass() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, BuildAndAddToZone(), AbstractRelic, IsAlive(), GetPosition(), Init(), GetRelicInfo(), ToDebugDictionary() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Update(), Stop(), RollNextSpawnTime(), MakeRelic(), Perpetuum.Services.Relics, IsValidPos(), catch() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, GetAll(), AddDefaultUnit(), AddUnit(), AddUserUnit(), RemoveUnit(), Perpetuum.Zones.ZoneEntityRepositories (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, RemoveComment(), RemoveSpecialCharacters(), return(), IsNickAllowedForPlayers(), IsAttributeName(), IsIPv4() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, RemoveRow(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), ExportTemplateAsync(), MatchesFilter(), OnIsLoadingChanged() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, HasFlag(), Any(), for(), GetLayerTypes(), ToString(), while() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnSaveClick(), OnStructuredEditClick(), OnReloadClick(), RobotTemplatesView(), Perpetuum.AdminTool.Views (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Get(), EntityDefaultReader(), foreach(), Exists(), TryGet(), Perpetuum.EntityFramework (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), foreach(), if(), LoadFlocks(), RandomPresence(), Perpetuum.Zones.NpcSystem.Presences (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, OnIsRecalculatingChanged(), QueueSave(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, LoadAsync(), catch() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByType(), RemoveEffectsByCategory(), GetEffectByToken(), CanApplyEffect(), EffectPropertyUpdateHelper, ContainsOrPending(), AddEffect() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), Strip(), UpdateState(), foreach(), BuildTopicFromState(), BuildChatAnnouncement(), for() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteToken(), WriteString(), WriteULong(), WriteLong(), WriteFloatBytes(), WriteEscapedString(), WriteInteger() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, EnableModifiers(), SetType(), Perpetuum.Zones.Effects, SetOwnerToSource(), SetSource(), WithToken(), WithTargetSelector() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, SapAttackerSpawner(), if(), CleanupAllAttackers(), CheckMessage(), CheckReinforcements() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Packet(), Perpetuum.Zones, CreatePacketHeader(), if(), AppendTarget(), AppendInt() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, LoadTerminalPositions(), Init(), if(), InsertChunk(), foreach(), catch() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, DeleteAllSparkTeleports(), CreateSparkTeleport(), foreach(), DeleteAndInform(), Perpetuum.Services.Sparks.Teleports, GetSparkTeleportDescriptionInfos() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator(), ApplyFieldEffect(), ApplyEffect(), CheckDeploymentAndThrow(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): Gate.cs, Rename(), PerpetuumException(), OnRemovedFromZone(), Perpetuum.Zones.Gates, OnEnterZone(), AcceptVisitor(), IsVisible() (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, for(), GetCurrentWeather(), GetNextWeather(), GetRandomWeather(), SetCurrentWeather(), Perpetuum.Services.Weather (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadAllSeasonsAsync(), LoadEquipmentSetsAsync(), LoadAvgPointsPerDayAsync(), LoadActivityRatesAsync(), LoadTiersAsync(), LoadObjectiveCompletionAsync(), LoadObjectivesAsync() (+7 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), Perpetuum.Zones.Decors, SpreadDecorChanges(), SampleDecorEnvironment(), SetDecor(), InsertDecorSql() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, if(), GetAllByCharacter(), Get(), HasMembers(), GetAllChannelNamesByCharacter(), Perpetuum.Services.Channels (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), AddProperty(), CalculateCleanDamages(), UpdateCleanDamages(), WeaponAmmo, UpdateAllProperties() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToDictionary(), TryGet(), ToString(), if(), Perpetuum.EntityFramework, GetOrThrow() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Execute_on_no_rows_returns_an_empty_list(), ExecuteScalar_returns_the_first_column_of_the_first_row(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Parameters_are_passed_through_by_name(), Execute_returns_one_record_per_row(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Perpetuum.Zones.NpcSystem.AI, FindNewCoverPositionAsync(), IsAtScreenTarget(), FindCoverPosition(), IsValidCoverPosition(), FindScreenPath(), ToHomeAI() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository, if(), USING(), TierDistributionRow(), return(), ObjectiveCompletionRow(), LeaderboardEntryRow() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): Area.cs, ContainsInInnerCircle(), ForEachXY(), AddBorder(), GetRandomPosition(), IntersectsWith(), GetHashCode(), GetPositions() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, SpawnFlock(), DynamicPoolPresence(), CreateDelayState(), CreateWaveState(), OnUpdate(), GetSummonerPlayer() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, AddMany(), Remove(), TryGetStanding(), ReloadStandingForCharacter(), ToDictionary(), StandingInfo(), Init() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnitOrThrow(), Perpetuum.Units.DockingBases, GetDefaultDockingBases(), GetDockingBase(), foreach(), GetMarket(), GetStationService() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetNonRedeemedCampaignIds(), GetGoodiePacks(), GetMyRedeemableItems(), GetAll(), CreateItems(), SetRedeemed(), LoadRedeemableItemById() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), RobotTemplateEditorViewModel(), SerializeSlots(), ToInt(), ReadModules(), for(), OnLegDefinitionChanged() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, RemoveMember(), SetRole(), Finish(), ChangeLeader(), CreateGang(), DisbandGang() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, DeleteById(), CreateFromRecord(), DeleteAll(), MoveToFolderById(), GetAll(), InsertOrThrow() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnRowPropertyChanged(), OnFilterTextChanged(), OnSelectedRowChanged(), TryAddNew(), ResolveEntityName() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), if(), Init(), OnEffectChanged(), OnApplyEffect(), WarmUpEnergyState(), EnergyStateFactory() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, DeleteSet(), AddMember(), CreateSet(), AddThreshold(), Perpetuum.AdminTool.ViewModels, OnSelectedSetChanged(), EquipmentSetsViewModel() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, TryAddNew(), OnRowPropertyChanged(), catch(), OnFilterTextChanged(), MatchesFilter(), NpcLootViewModel(), ResolveName() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, switch(), NormalizeNoise(), while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, FindStartPosition(), CreateMineralNode(), MineralNodeGeneratorBase() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, OnConnectionAccepted(), foreach(), Contains(), IsOnline(), Get(), switch(), Perpetuum.Services.Sessions (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, switch(), Perpetuum.Modules.Terraforming, OnAction(), SimpleTileTerraformingOperation(), PerpetuumException(), ConsumeAmmo() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectRemoved(), if(), OnZoneEffectAdded(), InitCollection(), OnEnterZone(), foreach() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, TranslationsView(), OnVmPropertyChanged(), Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnDataContextChanged(), OnRemoveSelectedClick() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Delete(), GetAll(), for(), AcceptVisitor(), foreach(), GravelLayer() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): Egg.cs, RemoveSummoner(), OnUpdate(), RemoveFromZone(), EndProgressBar(), Perpetuum.Zones.Eggs, UseItem(), ClearSummoners() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, GetCharacterMembers(), Create(), GetByCorporation(), DefaultAlliance, return(), Perpetuum.Groups.Alliances (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Init(), IEscalatingFlocksReader, GetMaxLevelForPresence(), if(), IEscalatingPresenceFlockSelector, EscalatingPresenceFlockSelector() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, InvalidOperationException(), Init(), GetContainer(), switch(), Start(), PerpetuumBootstrapper, SteamManager() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, for(), ClearFlocks(), CreateAndAddFlock(), LoadFlocks(), IGrowingPresence (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetEP(), GetByNameFromDB(), CreateRelicInfoFromRecord(), GetByIDFromDB(), RelicInfo(), GetLevel() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, Delete(), CreateStandingInfoFromRecord(), foreach(), GetStandingForCharacter(), DeleteNeutralStandings(), GetAll() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, var(), SeasonAddRate(), SeasonAddLeaderboard(), SeasonActivate(), SeasonAddObjective(), SeasonInfo(), SeasonDeactivate() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), AddMember(), AddNewCharacter(), GetBySchool(), DefaultCorporation(), return() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetTargetRange(), SetListable(), SetSourceRange(), UseTimeout(), SetLandingSpot(), SelectTypeByZones(), SetId() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GetPublicContainer(), GenerateName(), FieldTerminal(), GetFieldTerminalInfo(), catch(), UseItem() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoReader(), RelicSpawnInfo(), RelicSpawnInfoRepository(), Position(), CreateRelicSpawnInfoFromRecord(), Perpetuum.Services.Relics (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, while(), Perpetuum.PathFinders, Node(), ToString(), TestPath(), InvalidOperationException() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), return(), PathFinderNodePassableHandler(), OnProcessNode(), PathFinderDebugHandler(), Perpetuum.PathFinders (+6 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, DeleteMail(), catch(), return(), ListFolder(), Perpetuum.Services.Mail, NewMassMailCount() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Unsubscribe(), OnNext(), OnError(), OnCompleted(), OnSubscribe(), Perpetuum.Reactive (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, SendStateToAll(), CreateShutdownTask(), HostShutDownManager(), Perpetuum.Host, if(), Shutdown() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Perpetuum.Tests.Fakes.Data, ExecuteReader(), ExecuteNonQuery(), IndexOf(), FakeDbCommand(), Dispose() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, OnCloneSourceChanged(), foreach(), LoadCloneAsync(), nameof(), NewItemDialogViewModel(), InitializeAsync(), SeedTranslations() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfNullOrEmpty(), ThrowIfNotNull(), ThrowIfTrue(), ThrowIfZero(), ThrowIfFalse(), if() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), return(), IsCategory(), IsUniqueCategoryFlags(), IsCategoryExists(), GetCategoryFlagsTree() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, AddProperty(), AddEffectModifier(), Perpetuum.Zones.Scanning.Modules, ConsumeAmmo(), if(), GeoScannerModule() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), CheckZoneId(), ChatCommand(), catch(), CheckRequiredArgLength(), HandleLocalRequest(), if() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, IsHostileFor(), IsHostilePlayer(), AddThreat(), HasCommandBotPrimaryLock(), IsDetected(), UpdateVisibility(), Perpetuum.Zones.RemoteControl (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, AcceptVisitor(), Perpetuum.Modules.RemoteControl, RemoteCommandTranslatorModule(), SetupEffect(), OnStateChanged(), OnApplyingEffect() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), IsBetterThanOther(), OnInsertToDb(), LookUpTargetFromConfig(), if(), Perpetuum.Services.ProductionEngine.CalibrationPrograms (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), foreach(), LoadCoveredMaterialsAsync(), LoadConfigAsync(), RefreshNowAsync(), LoadPricingTraceAsync() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadRawTree(), LoadTree(), GetName(), Insert(), LoadByOwner(), Update(), GetFirstLevelChildrenByCategoryflags() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, GetFieldTerminal(), if(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), InRange(), CheckPvpState() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, if(), Decrease(), AddOverheatEffect(), RemoveAllOverheatEffects(), OverheatHandler(), lock() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), NofRunningMissions(), Perpetuum.Services.MissionEngine.AdministratorObjects, RemoveMissionInProgress(), MissionInProgressCollector, GetMissionsInProgress() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), return(), RemovePseudoThreat(), UpdatePseudoThreats(), RecalculateOptimalCombatRange(), AddBodyPullThreat(), LookingForHostiles() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): Position.cs, Position(), while(), Point(), TotalDistance2D(), DirectionTo(), IsInRangeOf2D(), GetUlongHashCode() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, fixed(), OnDisconnected(), OnProcessOutputPacketData(), IsConnected(), Dispose(), switch(), Perpetuum.Network (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetAllianceEidByCorporationEid(), GetPureCorporationFromAllianceByPostFix(), GetByAlliance(), GetCorporationName(), GetMegaCorporationEids(), GetAllianceName(), LoadAllianceRaces() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, Perpetuum.Groups.Alliances, switch(), return(), if(), GetAllianceInfo(), AllianceRoleHistory() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, IsWalkableForNpc(), SaveLayers(), Perpetuum.Zones, Position(), GetZ(), GetPassablePositionFromDb() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DrawDecorEnvironment(), DeleteDecorSql(), DecorObjectsToDictionary(), DeleteDecor(), SpreadDecorDelete(), Initialize(), SpreadDecorChanges() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), SearchForAvailableComponents(), SpawnRequiredComponentsAdmin(), ProcessComponentRequirement(), ScaleComponents(), ToDictionary(), GetRequiredComponentsInfo() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Stop(), Perpetuum.Zones.Terrains.Materials.Minerals, lock(), ProcessLayerActions(), RunAction(), Start() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository(), var(), return(), while(), LoadVelocityAsync(), LoadPriceIndexAsync() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, CheckMessage(), catch(), NpcSpawnEventHandler(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, OnPresenceExpired(), HandleMessage(), foreach() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, CreateLocalRequest(), Perpetuum.Tests.Fakes.Sessions, HandleLocalRequest(), ForceQuit(), FakeSession(), SelectCharacter() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, IsTerrainConditionsMatchInRange(), Perpetuum.Zones, ILayerFileIO, FindWalkableArea(), IsValidPosition(), using(), UpdateCorporation() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, RemoveFromZone(), Init(), Perpetuum.Services.Relics, PopRelic(), IsAlive(), IRelic (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, GetCharacterWizardInfo(), Factory(), foreach(), DoTeleport(), CreateRewardItems(), CharacterWizardInfo() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): Area.cs, SqrDistance(), Slice(), Union(), Clamp(), Area(), if(), Equals() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, GetItemInfo(), AppendPlayerTopScoresToPacket(), GenerateSpecimenProcessingItemList(), AppendTopScoresToPacket(), UpdateOrDeleteItem(), Perpetuum.Zones.Intrusion, SubmitItem() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, LoadSelectedDetailAsync(), AddItem(), BuildEnglishNameMap(), DeletePackage(), LoadAsync(), RemoveItem(), OnFilterTextChanged() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, RemoveSelected(), ResolveSpawnName(), TryAddNew(), SaveAll(), PresencesViewModel(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, DoBeams(), ArgumentOutOfRangeException(), DisplayMissionSpotsProcess(), CollectMissionSpots(), switch(), if() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, The_gap_still_in_progress_does_not_count_towards_the_longest(), Silence_is_reported_against_a_threshold(), The_longest_gap_survives_shorter_gaps_that_follow_it(), The_longest_gap_is_the_widest_interval_between_two_receives(), Receiving_data_resets_the_silence(), A_new_connection_has_not_been_silent() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Update(), NullMineralNodeRepository, GetAll(), Insert(), MineralNodeRepository() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateGrid(), Perpetuum.Zones.Terrains, TerrainUpdateNotifier(), Update(), if(), foreach() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, Perpetuum.AdminTool.ViewModels, QueueSaveBasketItem(), RemoveBasketItem(), RefreshAsync(), OnIsLoadingChanged(), catch() (+5 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord(), DrawOneCategory(), MissionTargetSuccessLogEntry, DrawEllipseOnPoint(), DrawMissionTargetLog(), ArgumentOutOfRangeException() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Update(), FeedbackTypeSelector, Point(), switch(), Perpetuum.Zones.Terrains.Terraforming, VisitTerraformingOperation(), VisitBlurTerraformingOperation() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfoManager(), SaveServerInfoToDb(), Serialize(), PostCurrentServerInfoToWebService(), ServerInfo, IServerInfoManager (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetUnits(), GetStaticUnits(), GetTeleportColumns(), GetBuildingsDictionaryForCharacter(), GetUnitOrThrow(), IsOverlappingWithCategory(), Perpetuum.Zones (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, ProcessQueueAsync(), Update(), RemovePlayer(), QueueItem, GetQueueInfoDictionary(), EnqueuePlayer(), Factory() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendByCorporationRole(), IMessageSender, ICorporationMessageSender, Perpetuum, SendToOnlineCharacters(), SendToCharacter() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, GetUseResult(), CreateInteractionBeam(), catch(), CreateSuccessBeam(), CanUseAndCheckError(), Update(), Perpetuum.Services.MissionEngine.MissionStructures (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnShowFlocksClick(), PresencesView(), OnSaveClick(), OnAddClick() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, catch(), AddEntityInfo(), Build(), AddItemInfo(), Visit(), HandleRequest() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionProgressUpdate, CheckStanding(), FromRecord(), MissionIssuer(), ToString(), MissionStandingChange() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Perpetuum.Zones, CancelLogout(), EnqueueLayerUpdates(), NullZoneSession, Stop(), SendBeam() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), Perpetuum, return(), ToVector2(), OffsetInDirection(), GetNonDiagonalNeighbours(), FloodFill() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomDummyDecoyOthers(), FilterByMissionLevel(), GetRandomByMissionLevelAndRaceID(), FilterByRaceID(), Perpetuum.Items.Templates, GetRelatedTemplateOrDefault() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ItemProperty(), AppendToPacket(), foreach(), IsRelated(), AddToDictionary(), ToDictionary(), ToPropertyModifier() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckFieldTerminalRange(), CheckActiveModules(), CheckCombatState(), CheckContainerType(), using(), HandleRequest() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, ToDictionary(), Perpetuum.Containers, PublicCorporationHangarStorage(), PerpetuumException(), if(), GetParentDockingBase() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, OnAggression(), IsHostileFor(), Kill(), IsHostilePlayer(), IsFriendly(), UpdateVisibility(), Perpetuum.Zones.RemoteControl (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), OnUpdate(), OnEnterZone(), ToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, GetLevelIncrease(), CreateWarmUpEnergyState() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, OnDeviceDead(), GetRegisteredCharacters(), IsAllProbesVisible(), if(), GetProbeInfo(), SendDeviceCreated(), SetDespawnTime() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), SetLogging(), ReloadItems(), OnLoadFromDb(), if(), AddItem() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, foreach(), AddOrUpdateIndustrialTargetWithValue(), Contains(), Clear(), ToDebugString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Perpetuum.Network, EnqueueCompletionSource(), OnReceived(), if(), Connect(), SendHandshake() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, if(), CollectMyMissions(), GetConfigMissionsByCategoryAndLevel(), foreach(), FromRecord(), MissionAgent() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnEnterZone(), GetConstructionRadius(), OnDead(), Initialize(), CheckDefinitionRelatedConditionsOrThrow(), using(), Perpetuum.Zones.PBS (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, InsertToDb(), DeleteFromDb(), GetDisplayType(), GetAsUnit(), Equals(), return(), UpdateWeightToSql() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, foreach(), IN(), GetDestinations(), ICustomRiftConfigReader, GetPosition(), GetExclusionCategories(), Perpetuum.Services.RiftSystem (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, OnApplyingEffect(), AcceptVisitor(), if(), CanApplyEffect(), ApplyEffect(), Update() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, ResetLogoutTimer(), EnqueueLayerUpdates(), Perpetuum.Zones, IZoneSession, CancelLogout(), SendBeamIfVisible() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, InitGame(), catch(), foreach(), InitContainer(), if(), TypedParameter(), Stop() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, if(), Ammo, GetParentRobot(), GetOrLoadParentEntity(), GetParentModule(), ModifyOptimalRange() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, Perpetuum.Units, AppendToPacket(), if(), OnArmorChanged(), HasFlag(), SetFlag() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), IsRoamingPosition(), GetHashCode(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, ToString(), for(), CompareTo() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Update(), Start(), using(), RefreshAsync(), Stop(), Refresh() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), if(), RelocateItems, HandleRequest(), Perpetuum.RequestHandlers (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTop10CorpAsync(), LoadTotalNicAsync(), Perpetuum.AdminTool.Economy, while(), LoadIdleNicAsync(), LoadSnapshotsAsync() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), ChangeAmmo, if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithSlot(), IBeamBuilder, Perpetuum.Zones.Beams, WithBulletTime(), Build(), WithTarget(), WithType() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, OnStateChanged(), DirectClear(), Clear(), if(), while(), StackFSM (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, IsDetected(), GetVisibility(), GetUnitsWithinRange2D(), GetVisibleUnits(), foreach(), UpdateVisibilityOf(), Perpetuum.Units (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, TakeSnapshotAsync(), TakeSnapshot(), Update(), Stop(), Perpetuum.Services.Economy, if() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetPrerequiredExtensionsOf(), GetExtensionsByAggregateField(), Perpetuum.Services.ExtensionService, GetRequiredExtensions(), GetExtensionPrerequireTree(), GetExtensionByName(), GetExtensionByID() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TwoPointIslandValidator(), LoadAllValidators(), TargetSelectionValidator(), IsTargetSelectionValid() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetMaterialMultiplier(), GetAdditiveComponent(), GetMaterialExtensionBonus(), GetFacilityInfo(), return(), Refine() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, using(), OpenMail(), Perpetuum.Services.Mail, SendWelcomeMailBeginTutorial(), SendWelcomeMailExitTutorial(), DeleteMail(), MoveToFolder() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCell(), FloodFill(), for(), foreach(), if(), Grid() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), GetDefinitionsByCategoryFlag(), IEntityDefaultReader, Perpetuum.EntityFramework, GetByName(), Get() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, PauseProduction(), GetAll(), if(), GetAllByFacility(), foreach(), ToDictionary(), ProductionInProgress() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, GetGangByMember(), CreateGang(), GetGang(), DisbandGang(), ChangeLeader(), SetRole() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, HasActivePresence(), for(), GetNextPresence(), GetAllActivePresences(), GetActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): Presence.cs, OnFlockNpcCreated(), ClearFlocks(), LoadFlocks(), FlockFactory(), CreateFlock(), RemoveFlock(), Update() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): Damage.cs, Perpetuum.Modules.Weapons, WithDamages(), WithAllDamageTypes(), DamageInfo(), CalculatePlantDamages(), CalculateDamages(), Damage() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, Perpetuum.AdminTool.EquipmentSets, SetIdExpr(), RawSqlChange(), BuildRenameSet(), BuildInsertSet(), BuildDeleteMember() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, Perpetuum.Zones.Terrains.Materials.Minerals, ToString(), ReadAll(), return(), if(), IMineralConfiguration (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, Perpetuum.Data, default(), IsDBNull(), GetValue(), GetStepper(), ToInsertString(), RecordToDictionary() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, RunTask(), Update(), SetSpawnDelay(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, SpawnNextWave(), IsValidSpawnPosition(), FindSpawnPosition() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Perpetuum.Groups.Corporations, return(), values(), GetProximityProbeEids(), Corporation, Get() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Perpetuum.Zones.PlantTools, WallHealer, OnUpdate(), OnEnterZone(), Kill(), IsMedicineLeft(), GetWallHealerRadius() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper(), SetDockingBaseVisibleOnMap(), Perpetuum.Zones.PBS, OnSave(), SetNetworkVisibleOnTerritoryMap(), NetworkMapVisibility() (+4 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), OnSaveClick(), OnRemoveClick(), OnAddClick() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ScanItems(), foreach(), if(), Perpetuum.Zones.Scanning.Modules, ContainerScannerModule, OnTargetScanned() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, ToDictionary(), InsertAndGetIdentity(), Perpetuum.Data, Update(), while(), CalculateHashCode() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetStorage(), foreach(), GetPricePerSecond(), GetDockingBase(), CreateSystemStorage(), CheckFacilitySlots(), InitConnected() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, ModifyValueByOptimalRange(), GetLineOfSight(), HandleOffensivePVPCheck(), if(), IsInRange(), SendModuleStateToPlayer(), CreateBeam() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, Perpetuum.Tests.Fakes.Data, RowsAffectedFor(), Record(), WhenNonQuery(), When(), foreach() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Insert(), DeleteFromDb(), FromRecord(), Init(), GetIssuerCorporationByCategory(), ToDictionary(), ToString() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), Update(), WriteLog(), ToRetreatIndustrialDroneAI(), ToAggressorAI(), GatheringIndustrialDroneAI() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToAggressorAI(), FillModuleActivators(), ShouldStopFleeing(), Perpetuum.Zones.NpcSystem.AI, Enter(), WriteLog(), ComputeRetreatDestination() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, Perpetuum.Services.RiftSystem, ZoneRiftConfig(), ZoneRiftConfigRepository(), GetZoneConfig(), ZoneRiftConfigReader(), GetForZone() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, CombatAI(), SetLockForHostile(), ProcessHostiles(), if(), BuildPath(), while(), TryPriorityStrategy() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToDictionary(), Perpetuum, if(), return(), GetHashCode(), Extension() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), Perpetuum.Services.TechTree, LogEventBase(), CorporationTechTreeLogger() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): SAP.cs, using(), SendSAPPlayerInfoPacketToPlayer(), OnRemove(), ExtendTimerOnce(), BroadcastSAPInfoPacket(), if(), foreach() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, GetStandingForCharacter(), Delete(), GetAll(), DeleteNeutralStandings(), Perpetuum.Services.Standing, IStandingRepository (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetGangIDByMember(), DeleteMember(), Delete(), Get(), GetAll(), Perpetuum.Groups.Gangs, Update() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadRawmatLast30Async(), LoadAsync(), LoadActivePlayerCountAsync(), LoadInsuranceCoverageAsync(), LoadNicOutLast30Async(), while() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, GetMySitesLog(), DoSiegeCorporationSharePayOut(), catch(), DoSiegeCorporationSharePayOutAsync(), foreach(), Perpetuum.Zones.Intrusion (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), PlantHarvester(), return(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), Factory() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnFlockRemoved(), if(), foreach(), OnFlockAdded(), Log(), Presence(), CreateAndAddFlock() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, GetHashCode(), ComputeDistrict(), FromXY(), Area(), ToArea(), Perpetuum.Collections.Spatial, while() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, BeamService(), Add(), Remove(), Perpetuum.Zones.Beams, foreach(), OnSubscribe() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnPickCategoryClick(), while(), OnSaveClick(), OnDiscardClick(), FindParentEntitiesVm(), OnAddStatClick() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsDetected(), HunterDrone(), if(), GetVisibleUnits(), UpdateVisibility(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): Egg.cs, BeginSummonState(), AddSummoner(), WaitForSummonersState(), Summoner(), Exit(), foreach(), if() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), AddProcess(), Update(), Perpetuum.Threading.Process, Start(), Stop() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsyncProcess(), AsTimed(), ToCompositeProcess(), Perpetuum.Threading.Process, TimedProcess(), ToAsync() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, NormalizeExtensionBonus(), AppendToPacket(), ArgumentOutOfRangeException(), Multiply(), AddToDictionary(), ToDictionary(), ToString() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetRandom(), TargetPropagatedPrimary(), TargetWithinOptimal(), TryInvokeStrategy(), TargetClosest(), CombatTargetSelectionStrategy(), GetStrategy() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), OnValidate(), ToDictionary(), Perpetuum.Items.Templates, OnBuild(), ItemScoreSum(), ModulesFromDictionary() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, RoamingState(), switch(), Update(), RunTask(), IsAllNotIdle(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, if(), Perpetuum.Zones.Teleporting, OnRemovedFromZone(), OnEnterZone(), TeleportColumn(), AcceptVisitor() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), foreach(), switch(), if(), ConvertIntArray(), converter(), ConvertFloat() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), Unequip(), UpdateProperty(), SimulateRobotPropertyModifiers(), ParentIsPlayer(), Perpetuum.Modules, GetPropertyModifiers() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, GetGenerators(), Generate(), foreach(), for(), if(), GetInfos() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, CollectBlockingHeight(), ToPosition(), Tile, ToDictionary(), SampleEnvironment(), ListEnvironmentDescriptions(), Position() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), TryGetStanding(), ReloadStandingForCharacter(), WriteStandingLog(), IStandingHandler, GetReputationFor() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetAll(), GetEnumerator(), foreach(), if(), GetLevel(), TryGet() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Update(), return(), GetAccessLevel(), Perpetuum.Accounting, PerpetuumException(), GetBySteamId(), GetAll() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, DrawEllipseOnPoint(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), DrawWorstSpotsMap(), GetColorBySpotType() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, An_ordinary_login_reports_no_ghost_at_all(), LoadAccount(), A_stale_login_with_no_session_behind_it_is_reported_as_a_flag_left_set(), A_stale_login_still_holding_its_session_is_reported_with_its_silence(), StaleLoginReportingTests(), TestSignInHandler() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, CreateRelicZoneConfigFromRecord(), GetMax(), RelicZoneConfigRepository(), RelicZoneConfig(), GetTimeSpan(), Perpetuum.Services.Relics (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Remove(), foreach(), if(), OnEffectChanged(), EffectHandler(), Update(), while() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), MakeRelic(), if(), GetNextRelicType(), Perpetuum.Services.Relics, OutpostRelicManager() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ToDictionary(), ToString(), OnHandleMissionEvent(), if(), ProgressCounter(), foreach() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildDeletePackageItem(), BuildInsertPackageWithItems(), BuildInsertPackageItem(), BuildInsertPackage(), BuildDeletePackage(), foreach() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLogger(), TopicChanged(), Perpetuum.Services.Channels, MemberJoin(), ChannelLoggerFactory(), IChannelLogger (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), PwdBox_PasswordChanged(), OnTestClick(), OnCancelClick(), if() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, if(), AddComponent(), foreach(), HasDuplicateIngredients(), RemoveComponent(), Perpetuum.AdminTool.NewItem (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildStatChanges(), AddIfChanged(), BuildInsertEntityWithStats(), if(), foreach(), RawSqlChange() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Save(), Update(), Perpetuum.Zones.CombatLogs, Log(), CombatLogger(), if() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Remove(), foreach(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), GetOrAddHostile(), Contains() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, using(), Start(), Update(), SubmitMore(), Perpetuum.Zones.PBS, GetLiveHighwaySegments(), BoundingArea() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, catch(), StopServer(), while(), StartServer(), PerpetuumServerService2(), if() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, TryCollectCoreConsumption(), ToDictionary(), OnUpdate(), GetChargeAmount(), CreateWarmUpEnergyState(), GetDebugInfo(), OnEnterZone() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, Every_documented_stored_procedure_exists(), Every_documented_function_exists(), DocumentedNames(), Perpetuum.Tests.Integration.Schema, StoredProcedureConformanceTests, RoutineNames() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, SetupEffect(), OnError(), OnAction(), ConsumePlasma(), NoxModule(), if() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), PerpetuumException(), Perpetuum.Zones.PlantTools, using(), return(), foreach(), CountNonDiagonalPlants() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, Perpetuum.IO, if(), MD5(), MoveLayerFile(), CreatePath(), WriteLayerAndMD5() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Perpetuum.Threading.Process, RemoveFirstProcess(), RemoveProcess(), IProcessManager, foreach() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, OptionalPropertyChangeEventHandler(), if(), GetUpdatedProperties(), OnPropertyChanged(), GetEnumerator() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlob(), UpdateBlobLevel(), Update(), if(), BlobHandler(), BlobEffectProperty() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Update(), IsMember(), Insert(), Perpetuum.Services.Channels, IChannelMemberRepository, GetAllByCharacter() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, return(), PrivateCorporation(), LogTransaction(), CanTransfer(), CanPayOut(), if(), GetMemberRole() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, foreach(), CompareTo(), FindNextRoamingPosition(), FindSpawnPosition(), TryGetMaxHomeRange(), while(), TryGetMinSlope() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, IsAnyRole(), GetRelatedRemoveAccess(), GetHighestContainerAccess(), HasAllRoles(), HasRole(), ClearRole(), CleanUpHangarAccess() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), TierInfo(), ToString(), return(), GetHashCode(), Equals() (+3 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Init(), GetRunningMissionsSql(), foreach(), CreateFromProgressUpdate(), CreateFromRecord(), Perpetuum.Services.MissionEngine.Missions, ToString() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), Perpetuum, Insert(), GetAll(), IReadOnlyRepository, Get() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Start(), Perpetuum.Zones.Beams, if(), Beam(), BeamBuilder(), BeamExpiredCallback() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), OnError(), SetupEffect(), RemoteSensorBoosterModule(), Perpetuum.Modules.EffectModules, OnApplyingEffect() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, LoadAll(), HandleRequest(), if(), ToDictionary(), foreach() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, SetupEffect(), switch(), Perpetuum.Modules.EffectModules, ShieldGeneratorModule(), UpdateProperty(), if() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ConfigOnlyAllowAdmins(), if(), Perpetuum.Services.Relay, Build(), Factory(), ToDictionary() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, foreach(), HasDuplicateConfigColumns(), AddConfigRow(), LoadFromClone(), Perpetuum.AdminTool.NewItem, Initialize() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), LoadByProductionId(), GetDecalibratedEfficiencies(), CreateFromRecord(), IsActive(), CalculateDecalibrationPenalty(), if() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), GetBonusWithConditions(), Perpetuum.Services.MissionEngine.MissionBonusObjects, AddBonus(), MissionBonusCollector, foreach() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlantSeedDeployer(), PlaceConcreteOrThrow(), IsWallAmountMatch(), for(), CheckNonConcreteAndThrow(), if() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, AddRelicToZone(), DoGetRelicListDictionary(), RefreshBeam(), UpdateRelics(), SpawnRelic(), using(), while() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, Perpetuum.Services.ProductionEngine, IsPrototypeDefinition(), GetProductionPriceModifier(), GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), IsItemResearchable(), GetOriginalDefinitionFromPrototype() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), switch(), IsPublic(), AggregateFieldExtensions(), GetFormula(), if() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, TcpConnection(), while(), OnReceived(), if(), OnProcessReceivedRawData(), Disconnect(), catch() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildIntrusionPacket(), BuildReinforcePacket(), GetRandomModifier(), Perpetuum.Zones.Scanning.Scanners, foreach(), Visit() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): Layer.cs, if(), fixed(), CopyAreaToByteArray(), GetArea(), CopyFromStreamToArea(), GetValue(), SetValue() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), Perpetuum, Decrypt(), Crypt(), for(), Encrypt() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): Item.cs, GetBasePropertyModifier(), if(), UpdateAllProperties(), Unstack(), StackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), AddPropertiesToDictionary() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, OnOnlineStatusChanged(), OnOrphanedStateChanged(), if(), OnConstructionLevelChanged(), ForceDeconstruct(), SetToDeconstruct(), SendAttackAlert() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, foreach(), for(), Perpetuum.Zones.Terrains.Materials.Plants, GetPlantRule(), GetPlantInfoForClient(), if() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Create(), EnqueueMove(), foreach(), ProcessQueue(), Perpetuum.Players, IsUpdateValid(), StopAndDispose() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendInt(), AppendGuid(), AppendByte(), AppendByteArray(), for(), BinaryStream(), ReadBytes() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, TransferCredit(), CharacterWalletHelper(), Perpetuum.Accounting.Characters, if(), GetWallet(), SubtractFromWallet() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, for(), Remove(), if(), GetItems(), Perpetuum.Collections.Spatial, GetNodes() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Perpetuum.Services.EventServices, Start(), Stop(), while(), Update(), Log(), AttachListener() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnNewEntityClick(), OnApplyCategoryClick(), EntitiesView(), InitializeComponent(), OnCategoryTreeSelectedItemChanged(), OnShowAllCategoriesClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, CreateNew(), OnPropertyChanged(), ApplySnapshot(), OnIsQueuedChanged() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Set(), IsSet(), Perpetuum.AdminTool.Entities, if(), foreach() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), ObjectiveFilterOption(), IsCategoryMatch(), ScoringModeOption(), foreach(), catch(), ActivityTypeOption() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), foreach(), catch(), BackgroundProcess(), if(), using() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Perpetuum.Data, ExecuteNonQuery(), CommandText(), DbConnectionFactory(), ExecuteSingleRow(), SetParameters(), Timeout() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, SetBalance(), if(), Perpetuum.Accounting, OnCommited(), GetBalance(), PerpetuumException() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, CreateNew(), ApplySnapshot(), EntityDefaultSnapshot, OnIsQueuedChanged(), Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), UserZoneUnitRepository(), if(), foreach(), Delete() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, RemoveFlock(), OnUpdate(), OnFlockAdded(), OnFlockAllMembersDead(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnSpawned(), foreach() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, ArtifactRepository(), InsertArtifact(), DeleteArtifact(), GetArtifactLoots(), GetArtifacts(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, GetTimeExtensionBonus(), InsuranceQuery(), GetFeeExtensionBonus(), catch(), GetFacilityInfo() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Dispose(), FakeDbConnection(), Perpetuum.Tests.Fakes.Data, Open(), CreateCommand(), Close() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, RemoveFromZone(), RemoteChannelDeactivated(), IsHostilePlayer(), OnBeforeRemovedFromZone(), Perpetuum.Zones.RemoteControl, OnUpdate(), SetBandwidthUsage() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, GetPlayer(), AddUnit(), GetUnit(), Enter(), RemoveUnit() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, while(), TerraformHandler(), SendAffectedPositions(), foreach(), DequeueTerraformingOperations(), EnqueueTerraformingOperation(), AffectedTile() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, catch(), Update(), CleanUp(), foreach(), if(), MarketCleanUpService() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnUpdate(), IsDeconstructAllowed(), foreach(), JoinChannel(), Kill(), OnEnterZone(), SetDeconstructionRight() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonCharacterPoints, Perpetuum.Services.Seasons, SeasonActivityRate, Season, SeasonObjective, SeasonPackageItem (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, OnUpdate(), Enter(), IsHostileCorporation(), IsHostile(), if(), EnergyStateFactory(), WarmUpCoreState() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ZoneConfigurationReader(), ToString(), Perpetuum.Zones, GetAll(), IZoneConfigurationReader, GetStorage() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), using(), UnpackItems(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, if(), FileLogger(), catch(), foreach(), Flush(), Factory() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Get(), DeleteByID(), Insert(), GetAll(), Perpetuum.Items.Templates (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToLong(), ToInt(), ToIntArray(), while(), Perpetuum.AdminTool.Templates, if() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Perpetuum.Services.TechTree, CreateFromDataRecord(), Extension(), GetEnablerExtension(), GetHashCode(), ToString(), Traverse() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), AddToFinishedMissions(), GetSuccessfullyFinishedMissions(), ResetFinishedMissionsOnServer(), if(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, Perpetuum.Modules, UnequipAmmoToContainer(), VisitAmmo(), GetAmmo(), InitAmmo(), ConsumeAmmo(), ClearChildren() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckState(), CheckReinforcements(), CheckMessage(), GetActiveReinforcments(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), OnSpawning() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), TradeAccept(), lock(), HandleRequest(), if(), catch() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, HasDuplicates(), foreach(), ExtensionPickItem(), AddRow(), Perpetuum.AdminTool.NewRobot, Initialize() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnSaveToDb(), OnRollbackTransaction(), OnEnlistTransaction(), BaseInfoToDictionary(), Entity(), if(), foreach() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ExtractWithinRange(), SetOnlineStatus(), OnLoadFromDb(), OnUpdateToDb(), PBSActiveObjectAction(), OnInsertToDb(), Perpetuum.Zones.PBS.EnergyWell (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, Insert(), GetCommon(), Update(), GetAllByCharacter(), GetAll(), Delete() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules, ModifyValueByReactorRadiation(), foreach(), OnError(), OnAction() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), Perpetuum.AdminTool.Views, EquipmentSetsView(), if(), InitializeComponent(), OnAddMemberClick() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), ExtensionPointActivator(), if(), PerpetuumException() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, WeatherService(), Perpetuum.Bootstrapper.Modules, foreach(), Load(), if() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, HandleRequest(), using(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), if(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), GetFittingPresetRepository() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Update(), Start(), Stop(), Perpetuum.Tests.Fakes.Sessions, ConfigOnlyAllowAdmins(), FakeRequest() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveAggModRow(), foreach(), LoadFromClone(), Perpetuum.AdminTool.NewItem, Initialize(), AddModPropertyRow() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddLanguage(), while(), TryAddKey(), UnusedLanguages(), Perpetuum.AdminTool.Translations, Load(), InvalidOperationException() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, InitializeComponent(), Close(), PickPrototypeCategory_Click(), PickAttributeMain_Click(), PickCategoryMain_Click(), PickCalibrationCategory_Click(), OnPreviewKeyDown() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Save(), OnBeforeRemovedFromZone(), foreach(), Perpetuum.Zones.RemoteControl, IsHostileFor(), OnUpdate(), using() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, HandleRequest(), using(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoForArtifact(), GenerateFakeInfoByChoosenPosition(), foreach(), if(), PickClosestTerminalForProduction(), PickClosestMissionLocation(), GenerateFakeInfoWithSearchOriginAndRandom() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentByUnit(), Perpetuum.Zones, ZoneExtensions, DrawEnvironmentForDecor(), CleanEnvironmentByUnit(), BlockingInfo(), CleanBlockingByDefinition() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), in(), TeleportDescriptionRepository(), if(), Insert(), Perpetuum.Zones.Teleporting (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, SqrDistance(), Vector2(), ToPosition(), if(), foreach(), for(), GetNeighbours() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), SocialConfirmPendingFriendRequest, CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, PerpetuumException(), HandleRequest() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), SetCorporationEid(), OnTick(), GetTargets(), OnRemoved(), if() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, ReadLock(), Write(), Read(), WriteLock(), TimeoutException(), if() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, return(), Perpetuum, Profiler, if(), for(), ExecutionTimeOf() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnAllMembersDead(), RemoveMember(), OnNpcCreated(), LootGenerator(), if(), AddMember(), Flock() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnOpenSettingsClick(), InitializeComponent(), OnLogoutClick(), OnCommitClick(), MainWindow(), Close() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, TryDecrypt(), using(), ZoneTicket(), Perpetuum.Zones, GetCharacterFromEncryptedTicket(), Encrypt() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, for(), if() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), IVolunteerCEOService, TakeOverCeoRole(), Perpetuum.Groups.Corporations, GetExpiredVolunteers(), AddVolunteer() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Perpetuum.Data, DbQueryFactory(), TransactionScope(), Query(), using(), CreateTransaction() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, UpdateRelatedProperties(), InitProperties(), CamouflageUpdate(), CheckCpuForModule(), CamouflageBonus(), BuildPropertiesDictionary() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, RobotHelper(), LoadRobotOrThrow(), GetRobot(), LoadRobot(), IsSelected(), if() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, WriteLog(), PaybackCollateral(), TransportAssignment(), ReturnToLocalPublicContainer(), PaybackHalfCollateral(), PaybackReward(), GetLocalPublicContainer() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Initialize(), OnSummonSuccess(), Perpetuum.Zones.Eggs, IsHostileFor(), if(), AcceptVisitor() (+2 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), CreateNew(), if(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), GetHashCode(), Perpetuum.Zones.Effects, if(), NewToken(), Equals() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneDamage(), ModifyDroneArmorMax(), Initialize(), AcceptVisitor(), ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount(), ModifyDroneRemoteRepairAmount() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), if(), IdleAI(), ToAggressorAI(), Update() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, NpcDeathLogEvent, Write(), WriteLogEventToDb(), PlayerDeathLogger(), Perpetuum.Players, if() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, foreach(), GetAllSparkExtensions(), GetExtensions(), GetAllSchoolExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetAllMajorExtensions() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, IStandingController, AddStandingInfoToDictonary(), IHaveStandingLimit, if(), ToString(), Perpetuum.Zones.PBS (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetCreditBalance(), Build(), SetCharacter(), Perpetuum.Common.Loggers.Transaction, SetInvolvedCharacter(), TransactionLogEventBuilder, SetTransactionType() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, EnqueuePlayer(), RemovePlayer(), SendReplyCommand(), IZoneEnterQueueService, Perpetuum.Zones, LoadPlayerAndSendReply() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), Cancel(), Lock(), Perpetuum.Zones.Locking.Locks, AcceptVisitor(), LockEventHandler(), Update() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, Get(), CreateRobotTemplateRelationFromRecord(), foreach(), RobotTemplateRelations(), Init(), Perpetuum.Items.Templates (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Perpetuum.Services.Channels, Update(), Insert(), Channel(), ChannelRepository(), Delete() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.PBS, PBSMakeConnection (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUnitsFound(), Perpetuum.Zones.LandMines, OnUpdate(), IsInRangeOf3D(), LandMine, GetNoticedUnits(), AcceptVisitor() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Perpetuum.Accounting.Characters, NotImplementedException(), GetAllByAccount(), Remove(), GetAll(), CachedCharacterProfileRepository() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnPropertyChanged(), if(), OnUnitScaleChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, Perpetuum, ReverseTensionedEaseInEaseOut(), Vector2(), TensionedEaseInEaseOut(), DistanceFalloff(), DirectionTo(), DirectionToVector() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, CheckExtensions(), CheckItemEnablerExtensions(), if(), ItemEnablerExtensionChecker(), Check(), Visit() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, HandleRequest(), catch(), foreach(), ZonePBSFixOrphaned, using(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, if(), ArgumentOutOfRangeException(), foreach(), Load(), Perpetuum.Bootstrapper.Modules, switch() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), if(), HunterPatrolAI() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, CanRefresh(), foreach(), EconomySinkEffectivenessViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Perpetuum.EntityFramework, Remove(), return(), ToGenxyString(), Set(), EntityDynamicProperties, Clear() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), ContainerMover, HandleRequest(), if(), foreach(), Perpetuum.RequestHandlers (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, IsInOperationRange(), Buy(), GetEntry(), CreateItemShopEntryFromRecord(), foreach(), EntriesToDictionary(), Perpetuum.Services.ItemShop (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, if(), Every_documented_content_invariant_holds(), ContentInvariantTests, FROM(), foreach(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Perpetuum.Tests.Integration.Content (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), PBSHighwayNode(), EnergyStateFactory(), Enter(), foreach(), ActiveEnergyState(), if() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), Build(), FormatConfigValue(), foreach(), if(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EntityDetailViewModel(), AddStat(), Discard(), EnqueueDelete(), RemoveSelectedStat(), Perpetuum.AdminTool.ViewModels, Save() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), ToGenxyString(), ModuleInfo(), if(), CreateFrom(), FittingPreset() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ReferenceEquals(), IsActivePresence(), DeactivatePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackerPresence(), SetActivePresence() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), OnError(), OnNext(), IEventProcessor, OnCompleted() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), CreateItem(), GetTargetContainer(), HandleRequest(), CreateItemRequestHandler(), using() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): Gate.cs, Gate(), for(), DeleteAndCleanUp(), UseGateWithCharacter(), if(), OpenOrClose(), using() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), OnBalanceUpdating(), CharacterWallet(), OnCommited(), Perpetuum.Accounting.Characters, GetBalance() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, CheckExtensionLevelAndThrowIfFailed(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Sparks, SparkTeleportUse(), HandleRequest() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingHandler(), SetStanding(), StandingsHolder(), OnStandingUpdated(), GetOrAddStandingHolder(), if(), foreach() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), BuildDelete(), foreach(), BuildInsert(), ComputeBulkChanges(), RawSqlChange() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, PBSReprocessEnablerNode, PBSResearchLabEnablerNode (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), CheckDeploymentAndThrow(), ApplyEffect(), OnEnterZone(), GetTargetUnits(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), Perpetuum.Services.EventServices, if(), HandleMessage(), DirectMessenger(), ChatEcho() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), Perpetuum.Zones.Scanning.Scanners, if(), Visit(), OnMineralScanned(), foreach() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), GetTeleportDescription(), HandleRequest(), GetTeleport(), VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), foreach(), if(), AutoMarketConfigViewModel(), LoadAsync() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), Perpetuum.Threading.Process, catch(), if(), AsyncProcess(), Stop() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), if(), OnReloadClick(), SeasonsView(), Perpetuum.AdminTool.Views, RequestBack() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshTemplatesAsync(), RefreshEntitiesAsync(), while(), Perpetuum.AdminTool.Common, LookupCache, foreach() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), CreateReportData(), foreach(), if(), Perpetuum.Zones.CombatLogs, CombatLogSaver() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), UnBanAll(), Perpetuum.Services.Channels, IsBanned(), IChannelBanRepository, GetBannedCharacters() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), Perpetuum.Zones.CombatLogs, switch(), ToDictionary(), if(), HandleCombatEvent() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), if(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), ToDictionary(), return() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), BuildDelete(), BuildInsert(), ComputeBulkChanges(), RawSqlChange(), Perpetuum.AdminTool.Editing (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, HasDuplicateFields(), foreach(), AddRow(), LoadFromClone(), RemoveRow(), Initialize() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, AcceptVisitor(), CreateWithRandomEID(), PublicContainer, Perpetuum.Containers, if(), GetOrThrow() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, GetHashCode(), Perpetuum.GenXY, ToDictionary(), string(), FromObject(), IsEmpty(), FromDictionary() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, GetGangIDByMember(), DeleteMember(), UpdateLeader(), Perpetuum.Groups.Gangs, InsertMember(), UpdateMemberRole() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, BackToList(), OnShowPackagesChanged(), foreach(), if() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnRepair(), AcceptVisitor(), if(), OnAction(), OnError(), RemoteArmorRepairModule() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), if(), SetOwner(), SaveToDb(), IntrusionSiteInfo(), Perpetuum.Zones.Intrusion (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Start(), RefreshQueue(), Update(), Perpetuum.Services.Relay, Stop(), foreach(), EnqueueAccount() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, HasValidLoots(), foreach(), CreateRelicLootFromRecord(), GetRelicLoots(), GenerateLoot(), RelicLootReader, IRelicLoot (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, GoodiePackHandler(), CreateFromRecord(), foreach(), for(), RedeemDone(), RedeemableItemInfo(), if() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), AcceptVisitor(), CreateSuccessBeam(), CanUseAndCheckError(), Use(), SimpleSwitch (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): Mission.cs, GetSlimInfo(), ArgumentOutOfRangeException(), GenerateMissionFromRecord(), LoadIssuer(), Mission(), InitIssuer(), switch() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), RareMaterialHandler(), Perpetuum.Zones.Terrains.Materials, GenerateRareMaterials(), CreateFromDbDataRecord(), foreach() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, AddNode(), GetNodesByArea(), WriteLog(), if(), RunAction(), TryGetNode(), GenerateNewNode() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), ClearPlantsCircle(), CreateGarden(), Perpetuum.Zones.Terrains, foreach(), ClearConcreteCircle(), action() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), RemoveFriend(), GetFriendSocialState(), GetFriends(), ICharacterSocial, Perpetuum.Services.Social (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Perpetuum.Services.Channels, UnBanAll(), UnBan(), IsBanned(), Ban(), GetBannedCharacters() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, if(), GetProperties(), EccmModule(), CreateEffect(), Perpetuum.Modules.EffectModules, UpdateAllProperties() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), LoadIssuer(), CheckConsistency(), IsExistingIndex(), foreach(), AcceptVisitor(), CoinQuantity() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), OnUnitLockStateChanged(), SelectOptimalLockTargetFor(), Perpetuum.Zones.NpcSystem, OnUnitEffectChanged(), OnUnitVisibilityUpdated(), UpdateUnitVisibility() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), CoveringAI(), BuildPath(), UpdateMovement(), while(), if(), WriteLog() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), GetFlock(), Perpetuum.Zones.NpcSystem.Flocks, GetFlockOrThrow(), MembersCount(), SpawnAllMembers() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, ToSha1(), Perpetuum.AdminTool.Data, AuthOutcome, AuthenticateAsync(), Authenticator(), if() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, if(), DoTerraform(), AcceptVisitor(), FillBufferWithCurrentAltitude(), return(), VisitTerraformingOperation(), Prepare() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketViewModel(), LoadAsync(), OnIsRefreshingChanged(), catch(), CanRefreshNow() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), if(), foreach(), Scan(), Perpetuum.Zones.Artifacts.Scanners, CreateLoots() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, if(), GetTrade(), TradeService, lock(), Perpetuum.Services.Trading, AddTrade() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), CreateLogEventFromRecord(), if(), GetLogEventRecords(), GetAll(), Perpetuum.Services.TechTree (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IntervalTimer(), Reset(), Update(), if(), Perpetuum.Timers, IsPassed() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), ClearAllConcrete(), Equals(), Perpetuum.Zones.Terrains, HasFlags(), TerrainControlInfo (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), DeactivatePresence(), IsActivePresence(), NpcReinforcementWave(), Perpetuum.Zones.NpcSystem.Reinforcements, SetActivePresence() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, Perpetuum.Services.ProductionEngine, switch(), IsSkipped(), ProductionComponent(), ProductionLiveComponent, EffectiveAmount() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), AddMember(), Factory(), ReprocessSession(), Perpetuum.Services.ProductionEngine, WriteSessionToSql() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), GenerateArtifactInfo(), Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), if(), DynamicArtifactInfo() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCharacters(), SetData(), SetupMessageSender(), WithError(), ToCorporation(), MessageBuilder(), if() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSCoreTransmitter(), AcceptVisitor(), GetDebugInfo(), PBSActiveObjectAction(), if(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsConfigMissionAvailable(), GetConfigMissionsByCategoryAndLevel(), IsCollectorAvailable(), CheckTutorialMissions(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, Create(), SetData(), PerpetuumException(), Perpetuum, if(), ToString() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, TransportAssignment(), if(), catch(), SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), foreach(), using() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, CalculateValue(), ApplyEffectModifiers(), AcceptVisitor(), Perpetuum.Modules.Weapons, UpdateProperty(), switch(), GetDamageBuilder() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), if(), SimulateFitting(), DecayChanceProperty(), PowerGridProperty(), CalculateValue(), AddProperty() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, if(), foreach(), OnMineralScanned(), BuildPacket(), Visit() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetResearchLevel(), IsMatchingWithItem(), ResearchKit(), GetResearchLevelByDefinition(), if() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, foreach(), EffectHelper(), GetEffectDefaultModifiersDictionary(), GetEffectInfosDictionary(), GetEffectInfo(), Perpetuum.Zones.Effects (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick(), InitializeComponent(), CategoryFlagsPickerWindow(), if() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Stop(), ForceSpawnRelicAt(), Start(), IRelicManager, Perpetuum.Services.Relics, GetRelicListDictionary() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Stop(), Update(), Start(), Perpetuum.Services.EventServices, GetTimeRemained(), GetBonus(), EndEvent() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructure(), if(), CreateSuccessBeam(), CreateInteractionBeam(), AcceptVisitor() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), Perpetuum.Zones.Effects, OnRemoved(), GetTargets(), OnTick(), AuraEffect (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, CheckDeploymentAndThrow(), ApplyEffect(), SetDespawnTime(), foreach(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), OnEnterZone() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, if(), SaveBitmapHelper(), SaveBitmap(), Perpetuum.Zones, Bitmap(), CreatePassableBitmap() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), DeleteAll(), GetApplications(), foreach() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrdersAsync(), ConsolidateStatistics(), ConsolidateStatisticsAsync(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Update(), Start() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), ComputeBulkChanges(), foreach(), if(), BuildDelete() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), ZoneSmooth, return(), foreach() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, GetRegisteredMembers(), DeleteRegisteredMembers() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), foreach(), Perpetuum.AdminTool.Editing, RawSqlChange(), BuildDelete(), ComputeBulkChanges() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), Perpetuum.RequestHandlers.Markets, using(), HandleRequest(), if(), foreach() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), GetAllianceEidByRace(), GetAllianceEidByPostFix(), GetIndustrialCorpByAlliance(), IsCorporationDefault(), LoadAllianceInfo(), if() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, RunSupportModules(), EnsureLock(), BuildPath(), if(), foreach(), UpdateMovement(), while() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), SetValue(), if(), OnPropertyChanged(), NullProperty(), OnAfterPropertyChanging(), CalculateValue() (+1 more)

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), IRoamingPresence, Log(), RoamingPresence(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, TeleportDescription, ToDictionary(), GetRandomTargetPosition(), if(), IsValid(), Perpetuum.Zones.Teleporting

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), if(), HunterSelfDestructAI(), RepathToTarget(), Update()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), using(), if(), GangLeave(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): Effect.cs, OnTick(), ApplyTo(), EffectFactory(), EffectEventHandler(), AppendToStream(), Perpetuum.Zones.Effects, Update()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), AddPresenceRowWindow(), InitializeComponent(), foreach()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), Load(), TryAddKey(), TryAddLanguage(), TranslationsViewModel()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, Factory(), AddKeys(), DeliveryHelper(), EnqueueProgressInfo(), if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers, Factory(), GetHistory(), WriteLogEventToDb()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Perpetuum.AdminTool.ViewModels, catch(), LoadAsync(), AutoMarketTradeListViewModel(), AddItem(), Remove(), QueueSave()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, Perpetuum.Zones, SendBeamsToPlayer(), for(), builderAction(), CreateSingleBeamToPositions(), CreateAlignedDebugBeam(), foreach()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Reset(), Perpetuum.Timers, Update(), TimeKeeper(), Start()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), CreateCorporationHangarStorage(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Perpetuum.Tests.Regression, Issue033EmptyFlockTests(), Invoke(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, ActivityEvent(), if(), HandleRequest(), MarketBuyItem(), using(), Perpetuum.RequestHandlers.Markets

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithExplosionRadius(), if(), WithAttacker(), WithDamage(), WithOptimalRange(), WithFalloff()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneDecorDelete, using(), PerpetuumException()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnReloadClick(), OnAddClick(), InitializeComponent(), NpcLootView(), OnSaveClick()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Prepare(), Perpetuum.Data, Commit(), GetValue(), Transactional, SetValue(), Rollback()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), using(), foreach(), CreateArtifactScanner(), BuildScanArtifactResultPacket(), Perpetuum.Zones.Scanning.Scanners

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, if(), ModuleActivator(), Visit(), Update(), TryActiveModule()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, RefreshAsync(), OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), CanRefresh(), foreach(), catch(), Perpetuum.AdminTool.ViewModels

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), LoadPlayerAndSendReply(), lock(), if(), while(), ZoneEnterQueueService(), SendReplyCommand()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Update(), TryPriorityStrategy(), Perpetuum.Zones.NpcSystem.AI, if(), InitSelector(), SentryTurretCombatAI()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, Perpetuum.AdminTool.Templates, ApplySnapshot(), CreateNew(), RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), RefreshOriginalFromCurrent()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), Perpetuum.Services.Daytime, GameTimeInfo(), FromTime(), FromCurrentTime(), GetDayState()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, if(), GetByName(), AcceptVisitor(), return(), SystemContainer(), Perpetuum.Containers.SystemContainers

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Trashcan, MoveToTrash(), Get(), IsItemTrashed(), Perpetuum.Containers.SystemContainers

### Community 636 - "Entity (Community 636)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), Perpetuum.Modules, DoExtractMinerals(), if(), AcceptVisitor(), OnAction()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), using(), SparkTeleportSet(), PerpetuumException()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Update(), Perpetuum.Services.Channels, Delete(), IChannelRepository, GetAll(), Insert()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Stop(), Update(), Start()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), foreach(), BitItem(), ComposeValue(), AttributeFlagsPickerViewModel()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, GateSetName, if(), HandleRequest(), using(), PerpetuumException()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactInfo(), GetArtifactLoots(), GetArtifacts(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, PerpetuumException(), MissionLocation(), if(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), Visit(), UpdatePositionById()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, CorporationVolunteerForCeo(), if(), HandleRequest(), using(), PerpetuumException()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), TargetPoorestTile(), TryInvokeStrategy(), TargetRichestTile()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetServerPosition(), DecorDescription, GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), FindQuaternionRotation(), ToDictionary(), Perpetuum.Zones.Decors

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), IPseudoThreatManager, AwardPseudoThreats()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, if(), Clamp(), IsApproximatelyEqual(), IsInRange(), Mix(), return(), IsZero()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, KioskSubmitItem, if(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Initialize(), AddResearchCost(), AddEnablerExtension(), AddTechTreeRow(), var(), Perpetuum.AdminTool.NewItem, LoadFromClone()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), Perpetuum, if(), Command(), CheckArguments(), foreach()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), foreach(), EquipModule(), ChangeModule(), return(), IsRobotNotAllowed(), InitModules()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, SessionDiagnosticsTests, Perpetuum.Tests.Unit, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, LogsToDictionary(), ContainerLogEntry, and(), in(), ClearLog(), SaveToDb(), Perpetuum.Containers

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), RelocateItem(), ReloadItems(), AddItem(), AcceptVisitor(), Perpetuum.Robots

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Insert(), foreach(), Get(), Update(), Perpetuum.Zones.NpcSystem.Flocks, PerpetuumException()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), Perpetuum.RequestHandlers.Trades, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), if()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, GetAll(), catch(), CreateUnit(), Perpetuum.Zones.ZoneEntityRepositories, ZoneUnitReader(), if()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), Perpetuum.RequestHandlers, if(), HandleRequest(), foreach(), MineralScanResultMove

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, for(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZonePlaceWall, using()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangKick(), PerpetuumException()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, ICentralBank, AddAmount(), CentralBank, SubAmount(), Update()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), EconomyInsuranceRepository(), LoadConfigAsync(), RecalculateAsync()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, if(), Equals(), GetHashCode(), ExtensionBonus(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets, if(), ApplySetEffect(), foreach()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), AddProcess(), RemoveProcess(), Perpetuum.Threading.Process, Start(), UpdateLoop(), while()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, if(), AddLanguageWindow(), InitializeComponent(), OnAddClick(), OnCancelClick()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToItem()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceRepository(), while(), Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceLoad

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, MatchesAnyRoot(), CategoryFlagsMask(), BuildFilteredList(), GetTierLabel(), return(), while(), Perpetuum.AdminTool.Packages

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnModuleUse(), IncrementPlayerScore(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, CreatePresenceConfigurationFromRecord(), GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, if()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), TargetBlinderModule(), AcceptVisitor(), AddProperty(), if(), Perpetuum.Modules.EffectModules

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), Entry(), Describe(), CategoryFlagsCatalog(), if(), Perpetuum.AdminTool.Entities

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers, if(), HandleRequest(), foreach()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), return()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, ItemShopBuy, if(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), if(), HandleRequest(), CorporationVoteCast, Perpetuum.RequestHandlers.Corporations, using()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), if(), Execute(), GenerateMineralNode(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), foreach(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), SignalParticipationAsync(), if(), MissionHandler()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), FlockSnapshot

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), _presenceFactory(), GetPresences(), OnPresenceExpired(), Factory(), LoadAll(), Perpetuum.Zones.NpcSystem.Presences

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), HandleRequest(), GangSetLeader(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendStartProgressBar(), SendPacket(), SendEndProgressBar(), foreach(), Perpetuum.Players.ExtensionMethods

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), catch(), DockAll()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), if(), Perpetuum.Services.EventServices, DiscordPinStateRepository, public()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), SuggestDescriptionToken(), LoadFromClone(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), OnCategoryFlagsChanged(), BasicPanelViewModel()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CleanUp(), if(), CharacterCleaner(), MissionForceAbort(), Perpetuum.Accounting.Characters, ProductionAbort()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), GetMaximalQuantity(), AddItem(), AcceptVisitor(), PerpetuumException(), Perpetuum.Containers

### Community 688 - "Entity (Community 688)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), ToDictionary(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), if(), IsBlocking()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), if(), DoDecay(), OnUpdate(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), GenerateNoise(), if(), foreach(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, if(), AddSafeSpawnPoint(), HandleRequest()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLogFormatter, ChatLoggerFactory(), Format(), ChatLogEvent(), Perpetuum.Common.Loggers, LogMessage()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): Robot.cs, InitComponents(), CheckEnergySystemAndThrowIfFailed(), GetRobotComponent(), foreach(), if(), StopAllModules(), ResetTimer()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, if(), foreach(), FittingPresetApply(), HandleRequest()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), foreach(), ExtensionRevert, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Start(), SessionCountWriter(), Perpetuum.Services.Sessions, Stop()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), ApplySnapshot(), CreateNew(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootSnapshot

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), BlockingInfo(), Perpetuum.Zones.Terrains, HasFlags(), Equals(), SetFlags()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), Enqueue(), if(), Perpetuum.Collections, PriorityQueue(), TryDequeue()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, if(), foreach(), BlurTerraformingOperation(), AcceptVisitor(), ProduceDirection()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, OnAction(), AcceptVisitor(), if(), DoHarvesting(), RemoteControlledHarvesterModule(), Perpetuum.Modules

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, Perpetuum.RequestHandlers, if(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), PerpetuumException()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), AcceptSocketCallback(), catch(), if(), Perpetuum.Network, ListenerHelper()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), Update(), Perpetuum.Timers, _action(), CreateWithRandom(), if()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, if(), CalculateValue(), foreach(), UnitProperty(), IsRelated(), Perpetuum.Units

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, ToString(), UnitLock(), if(), Equals(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), GetAll()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), ProcessFirstDamage(), CalculateAbsorbedDamage(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), foreach(), TakeDamage()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, PerpetuumException(), if(), Log(), CheckTargetConsistency(), SetTargetPosition_ConfigTarget(), switch(), ResetMyDictionary()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationRentHangar(), PerpetuumException()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Reset(), Extend(), TimeTracker(), Update(), ToString()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), if(), EffectBuilder(), foreach(), Build(), WithOwner(), WithDuration()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartMission(), StartAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), while(), using()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), HandleRequest(), CheckFieldTerminalRange(), StackItems

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, RefreshAsync(), catch(), CanRefresh(), Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), TotalIn(), var()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), if(), DequeueAccountInfo(), lock(), while(), SignInInfo(), SendQueueInfoToWaitingClients()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, Perpetuum.RequestHandlers.Zone.Containers, using(), CheckContainerType(), CheckFieldTerminalRange()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), GetMaterialExtensionBonus(), GetFacilityInfo(), foreach(), GetAdditiveComponent(), return(), Perpetuum.Services.ProductionEngine.Facilities

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), foreach(), AddFlockRowWindow(), OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangDelete(), if(), PerpetuumException(), using()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), GetAll(), Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), if(), AddSetThresholdViewModel(), foreach(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), foreach(), GetFriendSocialState(), GetFriends(), Perpetuum.Services.Social, ToDictionary(), SetFriendSocialState()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), foreach(), EntitiesModule, InitItems(), NamedParameter()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), if(), AddSetThresholdWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, Use(), GetUseResult(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), MissionSwitch()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), GetAngle(), for(), Perpetuum, LineTo(), IsInRange()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpot(), MissionSpotStat(), if(), GetRandomPointSpotsFromTargets(), GetTerminalPositionsFromZone(), foreach(), GenerateMissionSpotsFromPositions()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZonePutPlant, using(), PerpetuumException()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, INpcPresences, GetNextPresence(), GetAllActivePresences(), GetActivePresence(), HasActivePresence()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), AddAutoMarketItemWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Perpetuum.Network, ITcpConnection, Disconnect(), TcpConnectionEventHandler(), Send()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead(), GetNextSpawnTime(), GetRespawnTime(), ToString(), ToDictionary()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, IMineralNodeRepository, Delete(), GetAll(), Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, GetDestinationZones(), foreach(), GetAll(), MobileTeleportZoneMapCache(), IMobileTeleportToZoneMap

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, CreateNew(), ApplySnapshot(), PresenceRow()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, AnonymousProcess(), Create(), Update(), Stop(), Start()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, OnBalanceUpdating(), OnCommited(), GetBalance(), CorporationWallet(), SetBalance()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), Perpetuum.Bootstrapper.Modules, NpcsModule, Load(), if(), return()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), Empty(), foreach(), ArgumentException(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), Perpetuum.RequestHandlers, if(), foreach(), HandleRequest(), MineralScanResultDelete

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Perpetuum.Groups.Corporations, FlushCache(), Get(), GetAnyInfoDictionary(), LoadCorporateInfo(), ToDictionary(), RemoveFromCache()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, Perpetuum.AdminTool.Views, if(), OnAddClick(), InitializeComponent(), AddSetMemberWindow(), OnCancelClick()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, ProcessPathFindingQueue(), EnqueuePathFinding(), for(), Perpetuum.Services.PathFind, Update(), Stop(), Start()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), AddProperty(), if(), EnergyDispersionEventArgs(), EnergyDispersionModule(), Perpetuum.Modules

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), Stop(), Add(), if(), GetByAccount(), GetByCharacter(), OnSessionAdded()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, if(), foreach(), HandleRequest(), using(), RedeemableItemRedeem(), Perpetuum.RequestHandlers

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, MarketTaxChangeLogger(), Perpetuum.Services.MarketEngine, Log(), GetHistory(), Format(), LogEventFormatter()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, PopRelic(), if(), Perpetuum.Services.Relics, BuildAndAddToZone(), SetOutpost(), SAPRelic

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter, Perpetuum.AdminTool.Common, if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUnitEffectChanged(), AcceptVisitor(), OnEnterZone(), AddLock(), OnUpdate(), OnUnitTileChanged()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), CommandsModule, foreach(), GetCommands(), typeof(), Perpetuum.Bootstrapper.Modules

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), catch(), DoTeleportAsync(), Factory(), if()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, lock(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), SelectPrimaryTarget(), AttackHostile(), Exit(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToActiveAI()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetValue(), ILayer, Perpetuum.Zones.Terrains, GetArea(), SetValue(), SetArea()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), InsurancePayOut(), if(), InsuranceDescription, Perpetuum.Services.Insurance, PayOut()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), IsHostile(), EnqueueKill(), if(), SearchForMissionOwnerAndSubmitKill(), SetEP(), Npc()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayAsArtifact(), if(), Log(), MissionTargetRewardCalculator(), PayQuantityAndReward(), PayAsMineral()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), Perpetuum.Services.Sparks, foreach(), DeleteRelatedExtensions(), Spark, ToDictionary()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, Perpetuum.Zones.DamageProcessors, CombatEventArgs, DemobilizerEventArgs, DamageTakenEventArgs, KillingBlowEventArgs, SensorDampenerEventArgs

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), if(), AddProperty(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), AcceptVisitor(), Create(), InfiniteBoxContainer, if(), Perpetuum.Containers

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, NotImplementedException(), CachedReadOnlyRepository(), Get(), GetAll(), Perpetuum, Remove()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, if(), GangSetRole(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, LoginViewModel(), LoginAsync(), Cancel(), OpenSettings()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ExpiringLosHolder(), GetLineOfSight(), if(), UnitVisibility(), Perpetuum.Units, ResetLineOfSight()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), Get(), CreateRobotTemplateFromRecord(), Perpetuum.Items.Templates, RobotTemplateReader, if()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, if(), GetTrainingCorporation(), AcceptVisitor(), TrainingDockingBase(), return()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Update(), Start(), Perpetuum.Services.Sessions, Report(), StaleOnlineFlagCensus(), Stop()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Perpetuum.Groups.Corporations, Update(), Insert(), Get(), Delete(), CreateVolunteerCEOFromRecord(), NotImplementedException()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateFromRecord(), CreateNpcBossAddSpawn(), CreateOreNPCSpawn(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), Perpetuum.AdminTool.ViewModels, AutoMarketOrdersViewModel(), catch(), OnCategoryFilterChanged(), OnIsLoadingChanged(), RefreshAsync()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, PerpetuumException(), MixValues(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawRamp, using(), RampSample

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, TechTreeService(), Perpetuum.Services.TechTree, GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), NodeUnlocked()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, OnTargetScanned(), foreach(), if(), BuildScanResultPacket(), ScanItems(), UnitScannerModule, Perpetuum.Zones.Scanning.Modules

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), GangEffect, GetTargets(), Perpetuum.Zones.Effects, OnRemoved(), OnTick()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnPropertyChanged(), OnApplyEffect(), foreach(), GetTargetUnits(), CollectCoreConsumption(), PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), GetVolunteer(), AddVolunteer(), ClearVolunteer(), catch(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, RandomMovement(), Perpetuum.Zones.Movements, if(), Update(), Start(), SelectRandomDirection()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Compute(), EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), foreach(), Perpetuum.Robots.EquipmentSets

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), DeleteAndInform(), if(), DeleteInsurance(), SendInsuranceListToCharacter(), IsInsured(), return()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, MtProductRepository, if(), CreateMtProductFromRecord(), GetAll(), Get()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), Perpetuum.RequestHandlers.Markets, MarketInsertAverageForCF(), HandleRequest(), foreach(), if()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToDictionary(), ChannelMember(), Perpetuum.Services.Channels, HasRole(), ToString()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, if(), AddProperty(), AcceptVisitor(), SetupEffect(), TargetPainterModule(), Perpetuum.Modules.EffectModules

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, GetInfos(), Generate(), GetGenerators(), ILootGenerator

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), switch(), SetRenewRequired(), SetupEffect(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, while()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, PlantRuleLoader(), if(), foreach(), LoadPlantRulesWithOverrides(), LoadRuleByName(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), IncrementPlayerScore(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), Stop(), Perpetuum.Accounting, Start(), foreach(), catch(), using()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, Perpetuum.Tests.Unit, Min_returns_the_lower_of_the_two(), Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), ToBool_is_true_only_above_zero()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if(), using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), if(), Update(), foreach(), Perpetuum.Services.MarketEngine, MarketRobotPriceWriter()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, LotteryItem(), if(), AcceptVisitor(), PickRandomItem(), WeightInfo(), Perpetuum.Items

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, if(), Clear(), Get(), CharacterExtensions(), Remove(), Perpetuum.Services.ExtensionService

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, CreateCharacterProfileFromRecord(), Get(), GetAll(), CharacterProfileRepository, Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeUpdated(), CalculateSlope(), OnAltitudeAreaUpdated(), if(), SetValue(), Perpetuum.Zones.Terrains, return()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking, ILockVisitor, LockVisitor, VisitLock()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree

### Community 816 - "Entity (Community 816)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), SetCurrentWeather(), IWeatherService, Perpetuum.Zones, Perpetuum.Services.Weather

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseSpawnState(), NPCBaseGrowthState(), for(), if(), GrowthState(), GrowSpawnState()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, OnFinishOrNextClick(), Close(), if(), InitializeComponent(), Perpetuum.AdminTool.Views, SeasonWizardWindow()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), SetComponentsFromRunningTargets(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CollectComponentsFromIndustrialMissions(), ToDictionary(), SetTargetDefinition()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), ConnectionSettingsViewModel(), Save(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels, var()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), if(), PerpetuumException()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), RandomPassablePositionFinder(), if(), FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, CalculateValue(), if(), IsRelated(), switch(), SpeedMaxProperty()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, ValidatePlayer(), TeleportPlayerValidator(), TeleportUse(), if(), switch(), VisitTeleport(), VisitMobileTeleport()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, foreach(), ForceUpdate(), DeleteTreeButNotRoot(), DeleteTree(), LoadOrThrow()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, Perpetuum, IsNullOrEmpty(), default(), action(), for(), while(), return()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), if(), AddAutoMarketItemViewModel(), OnFilterTextChanged()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, catch(), DisplayException(), foreach(), if()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor(), ProduceDirection()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, if(), GetMissionLog(), HandleRequest(), RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions, MissionLogList

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, NpcSafeSpawnPointsRepository(), Add(), GetAll(), Delete()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostByED(), GetProductionCostModByED(), ProductionCostReader(), Perpetuum.Services.ProductionEngine, ProductionCost

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, CreateASICoin(), AddInfoToDictionary(), CreateTMCoin(), if(), RemoveFromContainer(), PerpetuumException()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), OptimalRangeProperty(), if()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, while(), HasArtifacts(), GetNextArtifactType(), GenerateArtifacts(), FindArtifactPosition(), foreach()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), catch(), CreateInteractionBeam(), CreateSuccessBeam(), AcceptVisitor()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), var(), Perpetuum.AdminTool.Export, ExportAsync(), ParsePartIds(), PartRef(), return()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleportAsync(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, if(), DoTeleport()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, if(), while(), SetPrimaryUpdateDelay(), UpdatePrimaryTarget(), SetLock(), CombatDroneAI(), BuildPath()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, InitializeComponent(), while(), RobotTemplateRelationsView(), OnAddClick(), OnReloadClick(), Perpetuum.AdminTool.Views, OnSaveClick()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessStuff(), ProcessEnquedAreas(), PBSHighwayHandler(), if(), foreach(), Init(), for()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), OnOkClick()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), CreateFromRecord()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), foreach()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), HandleRequest(), TechTreeResearch, foreach(), Perpetuum.RequestHandlers.TechTree

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, Update(), while(), Perpetuum.Zones, MiningLogEntry, Factory(), EnqueueMiningLog()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter, if()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), foreach(), ForceFactionStandings(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, if(), using(), HandleRequest()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), foreach(), while(), LayerFileIO(), CreateTerrainDataFilename(), for()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), AccountDelete(), HandleRequest()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Update(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), if(), fixed(), Perpetuum.Threading, Update()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, IsVisible(), InsertAveragePrice(), GetAveragePriceByMarket(), CreateCollector(), GetBaseEid()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, Perpetuum.RequestHandlers.Socials, using(), if(), HandleRequest()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitGravelLayer(), CompareTo(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, while(), VisitOreLayer()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint, using(), SendSafeSpawnPoints()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, if(), PBSSetReimburseInfo

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, InsertMember(), foreach(), GangRepository(), if(), NotImplementedException(), PerpetuumException()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), foreach(), if(), DeleteAllRegistered(), CorporationDocumentConfig(), CorporationDocument()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, PopRelic(), if(), Perpetuum.Services.Relics.Relics, ArenaRelic, SetAlive()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, if(), ReadMissionInProgressByRecord(), switch(), for(), FindMyStructure(), foreach()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetAllByDockingBase(), GetCommon(), GetAllByCharacter(), Perpetuum.Services.Sparks.Teleports

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, return(), UnitHelper(), GetAllPublicDockingBases(), CreateUnit(), DockingBaseHelper(), if()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), if(), LevelTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), ITeleportDescriptionRepository, GetAll(), Insert(), Perpetuum.Zones.Teleporting

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, catch(), FindUnsupportedKeywords(), if(), foreach()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), Perpetuum.Groups.Gangs, if(), ForceRemove(), GangInviteInfo()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, if(), ClearPlantBlocking(), IsPassable(), for(), IsBlocked(), DamageToPlantOnArea()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, GetAllByCharacter(), Convert(), Converter, DeleteFromDb(), Perpetuum.Groups.Corporations.Applications, InsertToDb()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, Perpetuum.Groups.Gangs, if(), foreach(), RemoveInvitesByGang(), GetInvite()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Clear(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), IIndustrialValueManager

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnReloadClick(), PresenceFlocksWindow()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), catch(), ZoneDrawDecorEnvByDef

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), GetDefaultPrice(), Factory(), GetAverageWorldPriceByComponents(), GetAveragePrice()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, Perpetuum, if(), for(), action(), using()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), using(), PBSRenameNode, HandleRequest()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, IZoneUnitRepository, Delete(), Insert(), Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 901 - "Entity (Community 901)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands, IsAdminCommand(), commandMethod(), CommandDelegate(), IsAdmin()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, Perpetuum.RequestHandlers.Production, if(), ProductionInProgressCorporation(), foreach(), HandleRequest()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production, using()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), ToDictionary(), foreach(), if(), Perpetuum.Zones.Teleporting

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, Perpetuum.Zones, GetPlayerOrThrow(), GetPlayer(), ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), GetCharacters()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Get(), GetAccessLevel(), GetBySteamId(), IAccountRepository, Perpetuum.Accounting

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnDamageTaken(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion, OnTakeOver(), IncrementNpcScore(), foreach()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), IEnvironmentHandler, SampleEnvironment(), Perpetuum.Zones.Environments, ListEnvironmentDescriptions()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), AddEffect(), IZoneEffectHandler, RemoveEffect()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, if(), Kiosk(), GetKioskInfo(), AcceptVisitor()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnItemCountChanged(), OnNameChanged(), OnSeasonCountChanged(), OnPropertyChanged()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, if(), CharacterCheckNick(), HandleRequest(), catch(), Perpetuum.RequestHandlers.Characters

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, where(), HighScoreService, UpdateHighScore(), Perpetuum.Services.HighScores, GetCharacterHighScores(), GetHighScores()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), OnAction(), foreach(), Perpetuum.Modules, if()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, CopyTo(), Contains(), TryGetValue(), Perpetuum.Collections, ContainsKey(), Clear()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, if(), RemoveEnablerExtension(), foreach(), RemoveResearchCost(), HasDuplicatePointTypes(), RemoveTechTreeRow()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, GetFinishedAndLastMissions(), if(), PerpetuumException(), SelectAndStartRandomMission(), SelectAndStartConfigMission(), TriggeredMissionStart()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionRemoveFacility()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), OnOkClick(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), ConvertBack(), EnumIntConverter, Convert(), Perpetuum.AdminTool.Common

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnTargetDefinitionIdChanged(), OnActivityTypeChanged(), InitializeMaterialLists()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, HandleRequest(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, using(), if()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), OnLoaded(), InitializeComponent(), Perpetuum.AdminTool.Views, EconomyInsuranceView()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), GetCurrentDayTime(), Subscribe(), Update(), Perpetuum.Services.Daytime, OnSubscribe()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, ItemShop(), UpdateGlobalPurchaseCount(), if(), PerpetuumException(), GetAll(), CheckStanding()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), LoginWindow()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), Perpetuum.Zones.PBS.Reactors, FeedWithItems(), CoreFromEnergyWell(), PBSActiveObjectAction(), GetDebugInfo()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), ExpiringPBSDockingBase(), SendMailStatusAsync(), BuildStatusMessage(), if(), OnFirst()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Log(), lock(), ColoredConsoleLogger(), switch(), Perpetuum.Log.Loggers

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, await(), OnFirstLoaded(), EconomyNicFlowView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), NormalFlock(), CreateMemberInZone(), if(), ModifyRespawnMultiplier(), Log()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, Perpetuum.RequestHandlers.Sparks, using(), SparkTeleportDelete(), if(), HandleRequest()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), HandleRequest(), CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, if()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), InitializeComponent(), OnCancelClick(), NewEntityWindow()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, MissionReset(), if(), HandleRequest(), using()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), Perpetuum.RequestHandlers.Missions, MissionFlush(), foreach(), HandleRequest()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, Perpetuum.RequestHandlers, AccountConfirmEmail(), HandleRequest(), if(), PerpetuumException()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest(), AccountBan(), if()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, using(), Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, if(), HandleRequest(), ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckFieldTerminalRange(), CheckPvpState(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckActiveModules(), CheckCombatState()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), if(), GetActivePresence(), HasActivePresence(), GetAllActivePresences()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), if(), AcceptVisitor(), ToDictionary()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), Visit(), Perpetuum.Items, foreach(), ItemRepairer

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), NpcBossInfoBuilder(), Perpetuum.Zones.NpcSystem, if(), GetBossInfoByFlockID()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), ZoneRestoreOriginalGamma, if(), for(), Perpetuum.RequestHandlers.Zone

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), ExecuteTerraforming(), return(), FillBufferWithCurrentAltitude(), if(), DisplaySlopesFromBuffer()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), The_connection_string_comes_from_perpetuum_ini()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), Perpetuum.Zones, LOSResult, CylinderIntersection(), LineOfSight(), GetAltitude()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostPrototyper, OutpostRefinery, OutpostMill

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_takes_a_reading_as_soon_as_it_starts(), Perpetuum.Tests.Unit, The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), if(), foreach(), UpdateChannel(), DiscordIntegrationMessage(), ChannelManager()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, CalculateCorePerTick(), AddProperty(), StealthModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), if(), Perpetuum.RequestHandlers.Channels, foreach(), HandleRequest()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, CreatePresence(), GetPresences(), IPresenceManager, AddPresence()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), GetCalibrationDefaults(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuranceBuy(), InsuraceFacility(), return(), if(), GetInsurancePrice(), foreach()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), Init(), Perpetuum.Services.ProductionEngine, Factory(), for(), ToDictionary()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), EnqueueHarvestLog(), HarvestLogEntry, Perpetuum.Zones, Update(), Factory()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), if(), InvulnerableEffect, OnTick()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateLongIDGenerator(), CreateIntIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator(), IntIDGenerator()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), SignInSteam(), Perpetuum.RequestHandlers, LoadAccount(), if()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, if(), CheckPlayersInRange(), CheckInactivePlayers(), PassiveHackingSAP(), foreach(), UpdatePlayerScores()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, ITradeService, GetTrade(), ClearTrade(), AddTrade()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Create(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), NodeUnlocked(), AddInfoToDictionary(), CachedTechTreeService(), Perpetuum.Services.TechTree

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onNext(), _onError(), AnonymousObserver(), _onCompleted()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionDeliver()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Perpetuum.Log, Error(), Exception(), Logger()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns(), using(), if(), foreach()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), if(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitReader(), foreach()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, Perpetuum.Host, OnStateChanged(), if(), catch()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, if(), HandleRequest(), using()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), Prepare(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, AcceptVisitor(), CanApplyEffect(), Perpetuum.Modules.EffectModules, SetupEffect(), OnError(), OnApplyingEffect()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), IsBetween(), GetHashCode(), ToString(), return(), Perpetuum

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RemoveAmmo(), if()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, OnPropertyChanged(), ActivityTypeOption(), if(), foreach(), ScoringModeOption(), ValidateStep1()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterGetProfiles(), foreach()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, GetCharacterIDs(), ToCharacter(), foreach(), if()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, OnAction(), if(), Perpetuum.Modules, ConsumeAmmo(), CoreBoosterModule()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), OnGathererMaterial(), CalculateEp(), if(), Perpetuum.Modules

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, if(), foreach(), AddWithStack(), AddMany()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), using(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, HandleRequest()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), PBSArmorRepairerNode(), EnergyStateFactory(), foreach(), if(), ActiveEnergyState()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), MarketGetDefinitionAveragePrice()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), Perpetuum.Modules, ArmorRepairerBaseModule(), ArmorRepairModule(), AcceptVisitor(), AddProperty()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Parse(), Message(), ToBytes(), Perpetuum

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach(), AddGenerator(), CompositeArtifactGenerator()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, FittingPresetSave(), HandleRequest(), using(), SendAllPresetsToCharacter()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), HandleRequest(), NpcPlaceSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnCancelClick(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views, AddKeyWindow()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDefinitionConfigDict(), GetDefinitionConfigUnits(), return()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Perpetuum.Data, Rollback(), InDoubt(), Commit(), _onCommit()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, TerrainLock(), Equals(), if(), AcceptVisitor()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, HandleRequest(), IntrusionSAPGetItemInfo, if(), Perpetuum.RequestHandlers.Intrusion, PerpetuumException()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetByTargetDefinition(), ComputeAmountOnDeconstruct(), ComputeAmountOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder(), Build(), CombatPrimaryLockSelectionStrategySelector(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), ExecuteHelper(), foreach(), DbQuery(), if(), SetParameter()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, OpenConnection(), Perpetuum.Tests.Integration.Infrastructure, DatabaseFixture(), InvalidOperationException(), if()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Clear(), Contains(), IThreatManager

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, HeuristicCalculator(), Heuristic(), _calculator(), Calculate()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, foreach(), if(), LoadSettingsFromFile(), Perpetuum.Common, SettingsLoader()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, PerpetuumException(), Perpetuum.Common.Loggers, if(), BuildCommand(), Log()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableLong(), OfNullableInt(), Identifier(), Of()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, HandleRequest(), CharacterWizardData(), CreateCharacterWizardData(), LoadCwData(), Perpetuum.RequestHandlers.Characters

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), UpdateAggro(), foreach(), NpcReinforcementSpawner(), if(), CleanupAllAttackers()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): Trade.cs, Factory(), SendFinishCommand(), GetItems(), Perpetuum.Services.Trading, TransferItems(), SetOffer()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), RandomFlockSelector(), if(), foreach()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): Zone.cs, MeasureUpdate(), UpdateSessions(), foreach(), UpdatePlayerPresence(), if(), UpdateUnits()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Perpetuum, RegisterCreator(), TryCreate(), if(), Factory

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), Perpetuum.AdminTool.ViewModels, RobotTemplateSlotViewModel(), while(), OnModuleDefinitionChanged(), PopulateModulePicks()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), Perpetuum.Services.TechTree, ITechTreeService, NodeUnlocked(), GetUnlockedNodes()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), DivideTicks(), Perpetuum, Max(), Divide(), Average()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, if(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangInvite(), PerpetuumException()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.29
Nodes (7): Module.cs, ApplyRobotPropertyModifiers(), AddProperty(), Module(), OnUpdateProperty(), foreach(), if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), if()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), Perpetuum.Groups.Gangs, GetInvites(), OnGangDisbanded(), foreach(), Stop()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel(), if(), OnFilterChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), Perpetuum.Zones.Teleporting, if(), GetWorldTargets(), foreach()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), foreach(), OnSpawned(), OnPresenceExpired(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), AddSafeSpawnPoint(), NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, if(), GoodiePack, for(), Perpetuum.Services.Relay, ToDictionary()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), FieldTerminalInfo, PerpetuumException()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetRegisteredCharacters(), ReloadRegistration(), Perpetuum.Zones.PBS, GetMaxRegisteredCount(), CharactersRegisterHelper()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, catch(), LargeHarvesterModule(), Perpetuum.Modules, CreateBeam(), if(), DoHarvesting()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), if(), AppSettingsStore, Load(), Perpetuum.AdminTool.Settings

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent(), AddNpcLootRowWindow()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, switch(), GetMyKillReports, Perpetuum.RequestHandlers, return(), HandleRequest()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), if()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), IntrusionScannerAmmo(), if()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), TechTreeInfoService, GetGroupInfos(), Perpetuum.Services.TechTree, GetPrices()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateUnlockedSparkFromRecord(), UnlockSpark(), SetSparkState(), SparkHelper(), CreateSparksListMessage(), if()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AddProperty(), ModifyValueByReactorRadiation(), Perpetuum.Modules, OnAction(), OnError(), AcceptVisitor()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy(), using(), HandleRequest()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), OnApplyingEffect(), CanApplyEffect(), AddProperty(), SetupEffect()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Update(), Remove(), AwardPseudoThreats(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging, if()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), IsActivePresence(), DeactivatePresence(), INpcPresence, Perpetuum.Zones.NpcSystem

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, Delete(), FlockConfigurationRepository(), if(), GetAll(), GetAllByPresence(), cast()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, incrementLifeSpan(), if(), using(), SetAlive(), SetLoots(), PopRelic()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, IEquipmentSetRepository, GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets, Init()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), GetNoticedUnits(), OnUnitsFound(), Perpetuum.Zones.ProximityProbes, UpdatePlayerVisibility(), ProximityProbe

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), if(), ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, Visit()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests, The_insurance_prices_columns_have_the_types_the_code_reads_them_as()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), KioskInfo

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, HasValue(), Perpetuum.AdminTool.Translations, OnPropertyChanged(), TranslationRow, if()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if(), PBSSetStandingLimit, using()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest(), BaseGetMyItems(), if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), CheckDeploymentAndThrow(), UpdateVisibility(), OnDead(), IsDetected(), if()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), InitializeComponent(), AutoMarketView(), if(), Perpetuum.AdminTool.Views

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, using(), HandleRequest()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_reports_how_many_it_cleared(), StaleOnlineFlagsTests(), Perpetuum.Tests.Unit, Clearing_stale_flags_says_nothing_when_none_were_set()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), catch(), foreach(), ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), Perpetuum.RequestHandlers.Characters, CharacterRename(), if(), HandleRequest()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterDelete(), using()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), if(), Check(), Argument(), Perpetuum

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, using(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, Perpetuum.Zones.NpcSystem.Presences, for(), DirectPresence(), CreateFlockConfigurationBuilder(), _flockConfigurationBuilderFactory(), LoadFlocks()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository(), Get(), Insert(), GetAll(), Perpetuum.Robots.Fitting

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, Advance_SimpleTarget(), if(), AdvanceTarget_WithQuantity(), PerpetuumException(), WriteSuccessLog(), MissionTargetInProgress()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Clear(), Add(), Perpetuum.AdminTool.Editing, ChangeQueue

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), CopyToClipboard(), if(), Perpetuum.AdminTool.Export, ExportScriptViewModel()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), DefaultZoneUnitRepository(), Insert()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), GetArtifacts(), IArtifactReader

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), AddProperty(), Perpetuum.Items, ServerWideEpBooster, Initialize()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Generate(), foreach(), CompositeLootGenerator(), Perpetuum.Services.Looting, GetInfos()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemShopList(), PerpetuumException(), if()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), if(), HandleRequest(), CorporationSearch

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), AccountUnban(), HandleRequest()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), if(), BaseListFacilities(), HandleRequest(), Perpetuum.RequestHandlers

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility, HandleRequest()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, TryGetRobotFromZone(), foreach(), HandleRequest(), switch(), Perpetuum.RequestHandlers, using()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, if(), ArtifactLootItems(), GenerateLoot(), TrainingArtifactLootGenerator()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, if(), GetEnumDictionary(), Perpetuum.Zones, DistanceConstants, foreach()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDockAdmin(), HandleRequest(), using(), ForceDock

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, if(), HandleRequest(), using(), ProximityProbeRemove, Perpetuum.RequestHandlers.Zone

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), GetInvites(), IGangInviteService, AddInvite(), Perpetuum.Groups.Gangs

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest(), MissionStart()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), AccountGet()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInviteReply(), if(), using()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, foreach(), catch(), RebuildPickItems(), OnPropertyChanged(), if(), RefreshFilter()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetTeleport(), SetSourceTeleport(), SetTargetZone(), SetSourceZone(), SetType()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), WithTargetPosition(), WithDuration(), WithPosition(), WithSourcePosition(), if()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, IsArmed(), if(), Arm(), Detonate(), Perpetuum.Zones.Effects

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, IState, Create(), _onUpdate(), _onEnter(), _onExit()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), if(), BuildCommand(), CorporationTransactionLogger, Perpetuum.Groups.Corporations

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, foreach(), Perpetuum.Timers, Update(), Add()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, IProcess, Stop(), Start(), Perpetuum.Threading.Process, Update()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeStaleLogin(), DescribeClosing(), DescribeCensus(), Perpetuum.Services.Sessions, Seconds()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), CoTEffect, OnTick(), Perpetuum.Zones.Effects, SetCorePerTick()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Get(), GetNameByZoneId(), Perpetuum.Zones, ZoneStorage

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, foreach(), Perpetuum.RequestHandlers.Markets, using(), MarketFlush(), HandleRequest()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), CheckReinforcements(), if(), OnSpawning(), ExpireWave(), DoSpawning()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, RespecToken, PerpetuumException(), if(), Activate(), Perpetuum.Items

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetCharacterHighScores(), UpdateHighScore(), IHighScoreService, Perpetuum.Services.HighScores, GetHighScores()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, OnBackClick(), InitializeComponent(), SeasonDetailView(), Perpetuum.AdminTool.Views, while()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), Position(), Perpetuum.EntityFramework, ToGenxyString(), return()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), InitializeComponent(), OnCancelClick(), NewTemplateWindow()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Build()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), OnPropertyChanged(), ShowPackagesPanel(), LoadAsync(), catch(), NewSeason()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), catch(), foreach(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, AnonymousDisposable(), if(), Dispose(), Create(), Perpetuum.Threading

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, if(), Perpetuum.RequestHandlers.Production, ProductionLineSetRounds(), HandleRequest(), using()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), action(), FromDictionary(), SetHomeRange(), Factory(), Perpetuum.Zones.NpcSystem.Flocks

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral(), foreach(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, EventListenerService(), catch(), PublishMessage(), NotifyListeners(), if(), lock()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), VisitTeleport()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentTake, using(), TakeTransportAssignment()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), if(), ZoneItemShopList

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), AddTemplateRelationRowWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow(), Perpetuum.AdminTool.Views, OnConfirmClick(), OnCancelClick(), InitializeComponent()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarPayRent, if()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Exit(), ToRetreatCombatDroneAI(), UpdateHostile(), ToAggressorAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, BodyPullThreatHelper(), if(), Visit(), Perpetuum.Zones.NpcSystem.AI, ProcessNpcThreats()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketGetInfo, HandleRequest()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), GetIntrusionLootInfos(), GetNpcLootInfos(), ILootService, Perpetuum.Services.Looting

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, CheckAccuracy(), Perpetuum.Modules.Weapons, GetDamageBuilder(), FirearmWeaponModule(), AddProperty()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), using(), NpcDeleteSafeSpawnPoint

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, Perpetuum.RequestHandlers, PerpetuumException(), if(), HandleRequest(), ZoneGetZoneObjectDebugInfo()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), while(), Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), if(), OnRiftRemovedFromZone()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, ItemPacker, Pack(), PerpetuumException(), if(), foreach(), Perpetuum.Items

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), InitializeComponent(), OnReloadClick(), Perpetuum.AdminTool.Views, if()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), using(), SocialDeleteFriend, if(), Perpetuum.RequestHandlers.Socials

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AcceptVisitor(), OnError(), OnAction(), AddProperty(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, PlaceOneType(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), GenerateRandomPointsOnly()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, HasFlag(), return(), EntityAttributeFlags(), Perpetuum.ExportedTypes, SetFlag()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), if(), SetupEffect(), ArmorHardenerModule, Perpetuum.Modules.EffectModules

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb(), FromRecord()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), CreateEffect(), GetProperties(), Perpetuum.Modules.EffectModules, UpdateAllProperties()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, if(), GetThis(), CreateInfoDictionaryForProximityProbe(), GetVisibleUnits(), UpdateVisibility()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Perpetuum.Zones.PBS, Update(), PBSObjectSaver(), if()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToDictionary(), ToString(), ExtensionInfo()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Enter(), Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToGatheringIndustrialDroneAI()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationTransfer

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationSetColor

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), CorporationHangarSetName, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), ZoneSampleEnvironment, using(), Perpetuum.RequestHandlers.Zone

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), DeliverSingleMission(), PerpetuumException(), DeliverMissionByRequest()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, HandleRequest(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, using()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), switch(), Perpetuum.RequestHandlers.Zone, ZoneClearLayer

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, BuildCommand(), Perpetuum.Accounting.Characters, if()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, SendStateToClient(), IRelayStateService, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), AddSetMemberViewModel()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), RobotTemplateRelationRepository(), while()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), DelegateLogger(), Perpetuum.Log.Loggers, Log()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, _formater(), Format(), DelegateLogEventFormatter(), Perpetuum.Log.Formatters

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), Wallet(), Perpetuum.Wallets, OnCommited(), GetBalance()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, foreach(), Perpetuum.RequestHandlers.Characters, CharacterList(), HandleRequest()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Visit(), Unpack(), Perpetuum.Items

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), if(), Perpetuum.RequestHandlers.Channels

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, Create(), Validate(), Build()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), ToEnumerable(), return(), Perpetuum.Data

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), GiftOpen()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, ToEnumerable(), GetNames(), if(), return(), for()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Init(), if(), EPBonusEventService(), using(), Dispose()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), CustomRiftConfig(), GetById(), Destination(), if()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), CheckEnablerEffect(), DoExtractMinerals(), DrillerModule(), foreach()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, if(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit(), HandleRequest()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentCancel

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, GetOrThrow(), GetContainersWithItems(), Container, return()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, if(), foreach(), ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts(), TrainingZoneArtifactReader

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailOpen

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), ErrorPacketBuilder(), Packet(), Perpetuum.Players

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), Reprocessor(), RealMaxSlotsPerCharacter(), ReprocessQuery(), if()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), SpawnRift(), PvpRiftSpawnPositionFinder(), RiftManager(), FindSpawnPosition()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), if(), LimitedBoxContainer, Perpetuum.Containers

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Clear(), Perpetuum.Tests.Fakes, Log()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, if(), HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSetParameter, if(), HandleRequest()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate(), using()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, using()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), Perpetuum.RequestHandlers, HandleRequest(), EpForActivityDailyLog

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), ToString(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, OnAction(), CanApplyEffect(), AcceptVisitor(), OnStateChanged()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), using(), GangCreate()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, foreach(), ZoneRemoveByDefinition

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), ToDictionary(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Factory(), Perpetuum.Zones.Scanning.Scanners, Scanner()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentDeliver

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), HandleRequest(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), OnValidate(), CreateFromDictionary(), Perpetuum.Items.Templates, ToDictionary()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, foreach(), CompositeLogger(), Log()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, if(), HandleRequest(), ZoneKillNPlants, Perpetuum.RequestHandlers.Zone

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, Perpetuum.Tests.Unit, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRuleTests, PlantRule_Health_ClampedToByteRange()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, JumpAnywhere(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), Perpetuum.Services.MarketEngine, MarketAveragePriceEntry()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, Perpetuum.RequestHandlers.Production, ProductionHistory, if(), HandleRequest()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionLineCalibrate()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate, HandleRequest(), using()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), switch(), if(), Create(), Modify()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion, if()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, CheckDockedState(), Create(), IContainerAccessChecker, switch()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, foreach(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListAll()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates, HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), IBlobHandler, ApplyBlobPenalty(), Perpetuum.Zones.Blobs

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), SendReimburseInfo()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, GoodiePackRedeem()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, HandleRequest(), using()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckFieldTerminalRange()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), GetTeleportDescriptions(), Activate(), ToDictionary()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, MassMail, ToDetailedDictionary(), ToSimpleDictionary()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp(), using()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, GetByPresence()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), CanRefresh(), OnOrderTypeFilterChanged(), foreach(), if()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, Activate()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Perpetuum.Zones.Scanning.Scanners, Visit(), OnMineralScanned()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, IsPassed(), Perpetuum.Timers, GlobalTimer(), if()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), CanRefresh(), Perpetuum.AdminTool.ViewModels, AutoMarketStatisticsViewModel(), RefreshAsync()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), using(), UpdateControlInfoWithinRange(), for(), if()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases, Visit()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, Perpetuum.Zones.Terrains, if(), for(), IsValidPosition()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Update(), Exit(), ReturnToHomePosition(), Perpetuum.Zones.NpcSystem.AI

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Clear(), DateTimeOffset(), foreach(), Perpetuum, HandleRemovedCacheItem()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, LoadAllAsync(), Perpetuum.AdminTool.Npc, FlockSummary, LoadByPresenceAsync()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRepair()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMulti(), using(), HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, SetCredit(), CharacterCreditService, GetCredit()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), TransferData(), Perpetuum.RequestHandlers, if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting, GetAll()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), Dispose(), if(), PlayerMoveCheckQueue(), catch()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), OnError(), Observer, Dispose(), Perpetuum.Reactive

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingReward(), TrainingRewardRepository()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), Perpetuum.Zones, ZoneManager, IZoneManager, TryGetPlayer()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, if(), MissionGetOptions(), HandleRequest()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), GetAllBySparkID(), Perpetuum.Services.Sparks, SparkExtensionsReader

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), var(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy, while()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), Perpetuum.AdminTool.Loot, LoadAllAsync(), NpcLootRepository()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), GetBlockingHeight(), CheckConsistency(), PlantRule(), ToString()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, ProductionReprocess(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), GangInviteService(), AddInvite(), Update(), Start()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild(), HandleRequest()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules, GangModule()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), HandleRequest(), MissionAbort(), Perpetuum.RequestHandlers.Missions

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo, HandleRequest()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), Perpetuum.Services.Weather, _onNext(), WeatherEventListener()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, LoggersModule, LoggerCache(), ChannelLogger()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Perpetuum.StateMachines, Update(), FiniteStateMachine, ChangeState()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if(), TileScannerAmmo()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, fixed(), catch(), SetKeepAlive()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), return(), Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition(), ValidateMessage()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Perpetuum.Zones.Beams, Clear(), Add()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), HandleRequest(), CorporationVoteSetTopic, Perpetuum.RequestHandlers.Corporations

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), ProcessDamage(), lock(), DamageProcessor(), OnRequipUnit()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, catch(), if(), RecalculatePricesAndRenewOrders(), Init(), using()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), GetMarketState(), MarketStateRequestHandler()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Perpetuum.Tests.Unit, RecordingLoggerTests(), Info_is_recorded(), Exception_is_recorded_as_an_exception_event()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetReimburseInfo, SendReimburseInfo()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), ProductionCancel(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), if(), PollGet, Perpetuum.RequestHandlers

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, DoGiveExtensionPointsToAccounts(), Update(), GiveExtensionPointsService, WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Get(), Remove(), ICharacterExtensions

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, if(), EffectPacketBuilder(), Build()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), if(), SaveToDb(), foreach(), return()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ItemScannerModule(), HandleOffensivePVPCheck(), ScanItems(), BuildScanResultPacket()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, Perpetuum.Zones.PBS, PBSActiveObject(), PBSActiveObjectAction(), LazyInitCycleTime(), OnUpdate()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), return(), Update(), Perpetuum.Services.RiftSystem.StrongholdRifts, foreach()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), if(), ExtensionReader(), GetEnablerExtensions(), GetAllRaceExtensions()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEvent, TransactionLogEventBuilder(), Builder()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), return(), Perpetuum, GetHashCode(), FromLength()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), MailDeleteFolder, using(), Perpetuum.RequestHandlers.Mails

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, GetCharacterSocial(), Perpetuum.Services.Social, if()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), GetRifts, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitGravelLayer(), VisitLiquidLayer(), LayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterSetNote, HandleRequest(), if()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), ApplyEffectModifiers(), CalculateValue(), switch()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), CheckSlope(), SlopeLayer(), UpdateSlopeByArea(), for()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterIsOnline()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), TryAdd(), OnPropertyChanged(), if(), catch()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, Dock

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, FittingPresetList, SendAllPresetsToCharacter(), HandleRequest()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), MailOpen, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, if(), Start(), Perpetuum.Threading.Process, Stop(), catch()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, GetWinnerCorporationEid(), DestructionSAP(), AppendTopScoresToPacket(), if(), OnDead()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, OnSummonSuccess(), Initialize(), NpcEgg

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, RandomCalibrationProgram(), foreach(), CollectComponentsFromMission(), if(), SetComponents()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionResearch()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), HandleMessage(), TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionUnrepairItem

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, IsRelated(), CalculateValue(), foreach(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, InactiveAI(), ToInactiveAI(), Enter()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), INpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Init(), ProductionComponent(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine, ItemResearchLevelFilter()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneItemShopBuy

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY(), HandleRequest(), foreach()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, if(), Perpetuum.Zones.Scanning.Ammos, ArtifactScannerAmmo(), AcceptVisitor()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), Perpetuum.RequestHandlers.Markets, MarketTaxChange, HandleRequest()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), HandleRequest(), EnableSelfTeleport(), Perpetuum.RequestHandlers

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), WarmUpenergyState(), ActiveEnergyState(), if(), EnergyStateFactory()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), using(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), ToRetreatCombatDroneAI(), Update()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete(), using()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), _converter(), DelegateConverter(), Perpetuum.Converters

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), HandleRequest(), CorporationHangarFolderSectionCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), Ping

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, if(), RelicLoot(), RelicLootGenerator(), GetLootItemBuilder(), RelicLootItems()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, Update(), Delete(), if(), Insert()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), ExportScriptWindow(), OnCloseClick()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, Perpetuum.RequestHandlers.Missions, MissionAdminListAll(), HandleRequest(), foreach()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), if(), int(), GetHashCode(), Perpetuum.Services.Sessions

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, StackSelection, HandleRequest(), using()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterTransferCredit

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper(), Perpetuum.Zones.Teleporting

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), Build(), foreach()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), if(), Perpetuum.Deployers, CreateDeployableItem(), PerpetuumException()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), AggressiveBehavior(), switch(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), foreach(), if(), AddLogEntry(), ContainerLogger()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, GetTargetsByPosition(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), if(), AddProperty()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), AddProperty(), ApplyFieldEffect(), FieldEccmEffectGenerator(), if()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), HandleRequest(), SetRobotTint, Perpetuum.RequestHandlers

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), Perpetuum.RequestHandlers, HandleRequest(), GetZoneConfigDictionary()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetLayerByType(), ITerrain, Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), GetNews, HandleRequest(), Perpetuum.RequestHandlers

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, CorporationRename(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ToString(), Threat(), Multiply()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), LoadItem(), Perpetuum.Items.Helpers, LoadItemOrThrow(), if()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), EntityFactory(), Perpetuum.EntityFramework, if()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), Load(), RelicsModule, Perpetuum.Bootstrapper.Modules

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure, HandleRequest()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, if(), Perpetuum.Services.Mail, toDictionary()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, Init(), CachedRobotTemplateReader()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), WithDefinition(), With(), SetID(), FlockConfigurationBuilder()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), Factory(), switch(), GetOrAddCorporation(), Perpetuum.Groups.Corporations

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, BaseGetInfo()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterSearch

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), using(), if(), while(), new()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, ZoneCopyGroundType(), HandleRequest(), for()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), GetInfos(), Perpetuum.Services.Looting, NullLootGenerator

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), PBSGetTerritories, GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, foreach()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), HandleRequest(), foreach(), while(), Perpetuum.RequestHandlers

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, IN(), for(), LoadAsync(), LoadCloneExtendedAsync()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterNickHistory

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, ProcessManager(), catch(), if(), foreach(), StopProcess()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, LogExceptions(), catch(), if()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), CachedTechTreeInfoService(), GetNodes()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, using(), RedeemableItemActivate(), HandleRequest()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Update(), Perpetuum.Tests.Fakes.Sessions, Insert(), GetBySteamId(), FakeAccountRepository()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Update(), FillModuleActivators(), Enter()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, if()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), CorporationForceInfo, using(), Perpetuum.RequestHandlers.Corporations

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterPatrolAI(), Enter(), Update()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToEscortCombatDroneAI(), Update(), ToRetreatCombatDroneAI()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), Perpetuum.Zones.Beams, GetBeamDelay(), GetBeamByDefinition()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, Perpetuum.Modules.Terraforming, ConsumeAmmo(), OnAction(), CreateBeam(), using()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), CreatePresence(), AddPresence(), foreach(), if()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), OnUpdated(), Layer(), OnAreaUpdated(), OnUpdating()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, foreach(), HandleRequest(), IntrusionEnabler()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Perpetuum.Builders, Build(), builder()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), foreach(), Perpetuum, if()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), VolunteerCEO, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, GetByDefinition(), DefaultPropertyModifierReader, Init(), Perpetuum.Items

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, ArtifactLoot(), IArtifactLoot, GetLootItemBuilder()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, PopulatePicks(), if(), LoadFromGenxy(), foreach(), RebuildSlots()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, IAltitudeLayer, GetValue(), Perpetuum.Zones.Terrains, GetAltitude(), return()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), ToDictionary(), Perpetuum.Zones.Intrusion, ToString()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, Ground(), Point(), GetCenter(), GetRandomPosition()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), TrainingKillSwitch, if(), Perpetuum.Zones.Training

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), if(), MissionArtifactGenerator()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultUploadFromItem

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), HandleRequest(), MailUsedFolders, Perpetuum.RequestHandlers.Mails

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), Perpetuum.RequestHandlers.Missions, MissionResolveTest(), HandleRequest()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), StackTo, HandleRequest(), Perpetuum.RequestHandlers, catch()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), Perpetuum.RequestHandlers.Standings, HandleRequest(), if()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), IsDefinitionDynamic(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using(), ForceStanding()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, if()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), Update(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), CorporationVoteStart, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), if(), Perpetuum.Services.Relay, Update()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ProximityProbeSetName()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess(), if(), return(), foreach()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct, HandleRequest()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, Perpetuum.Services.Seasons, ISeasonService, OnCharacterLogin(), RecordActivity()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, GetLootItems(), if(), IsInAssignment(), foreach(), PrintDebug()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), HandleRequest(), ExtensionReset, Perpetuum.RequestHandlers.Extensions

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), Perpetuum.Collections.Spatial, Query(), while(), foreach()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), CopyAreaToByteArray(), IUpdateableLayer

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, MassMailDelete, using(), HandleRequest()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), TransportAssignmentGiveUp, using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, Initialize(), AddProperty(), RemoteControlledUnit

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), if(), Perpetuum.Deployers, CanDeploy()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Artifact(), ToDictionary(), Perpetuum.Zones.Artifacts, ToString()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CreateTargetItem(), CheckGlobalLimit()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate(), if(), HandleRequest()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), RequestStarterRobot, Perpetuum.RequestHandlers, HandleRequest()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, Perpetuum.RequestHandlers.Markets, MarketInsertStats, HandleRequest(), using()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), AddReader()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), catch(), return(), SetDecor(), if()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete, using()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, IPropertyModifierCollection, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), LootInfo(), Perpetuum.Items, Open()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToString(), ToDictionary(), Perpetuum.Services.Social

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, ToString(), ToDictionary(), randomQuantity(), GetHashCode()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, AddProperty(), AcceptVisitor(), OnError(), OnAction()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Activate(), Perpetuum.Items

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, CheckResult(), GetRandomPos(), FindClosestWalkable(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), HandleRequest(), ChangeModule(), Perpetuum.RequestHandlers

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), Perpetuum.Services.Sparks, UnlockedSpark(), if()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, Create(), CommandArgs(), AdminCommandData

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, Update(), foreach()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), ZoneExtensions, Perpetuum.Zones, FindContainerOrThrow(), FindContainer()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), MaterialInfo, Perpetuum.Zones.Terrains.Materials, ToItem()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToEscortIndustrialDroneAI(), Enter()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTarget(), Visit_MissionTargetProduction(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, lock(), PathFindService(), catch(), if(), while()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, SignOut, HandleRequest(), using()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, HandleRequest(), using(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDeleteMyApplication

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, ExtensionHistory(), HandleRequest(), GetExtensionHistory()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, Perpetuum.AdminTool.Settings, BuildConnectionString(), ConnectionSettings, if()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), Build()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, IsPassable(), while(), Generate(), Build()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems, Perpetuum.RequestHandlers

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), MineralScanResultCreateItem, using(), Perpetuum.RequestHandlers

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), AddProperty(), DetectionModule(), Perpetuum.Modules.EffectModules

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, LayerAreaUpdated(), INotifyLayerUpdated, LayerUpdated()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), RegisteredPlayer(), if(), OnPeriodOver(), foreach()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, RobotEmpty, using(), HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), DirectionalScannerAmmo, if(), Perpetuum.Zones.Scanning.Ammos

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, GetHashCode(), AddWeight(), WriteLog(), PBSConnection(), if()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), UpdateNews

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentSubmit, using()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefine(), using()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), MissionStartFromZone()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), Load(), Perpetuum.Bootstrapper.Modules, RobotTemplatesModule

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), TryGetMiningAmmoModifier(), CalculateValue(), Perpetuum.Modules, ApplyMiningAmountModifier()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), ForceConfirmEmail(), Perpetuum.Accounting, Account

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), if(), TryInvokeCommand(), ParseAdminCommand(), WriteLogToDb()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcListSafeSpawnPoint

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, RobotSetup(), foreach(), if()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, WreckBeamBuilder(), GetWreckBeamType(), Build()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationCeoTakeOverStatus()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, CorporationCreate(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, GenxyException(), PerpetuumException(), switch(), if(), CanUse()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), if(), ItemPriceHelper(), Visit(), PriceCalculator()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), if(), GetMember(), Channel(), SendToOne()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Perpetuum.Services, DoRefresh(), Update()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, GetTagger(), ITaggable, Perpetuum.Units, Tag()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, NullMovement, Update(), Start()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, catch(), using(), OnPBSStartFacility(), OnPBSStopFacility(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeStart(), using()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), if(), HandleRequest()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, CorporationDocumentDelete, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Get(), IPresenceConfigurationReader, GetAll(), Perpetuum.Zones.NpcSystem.Presences

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, HandleRequest(), Perpetuum.Host.Requests, RequestHandlerProfiler()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationMyStandings()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, return(), Create(), Perpetuum.Containers.SystemContainers

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), LoadExtensionCategories()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, MarketCleanUp(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, GetStanding(), SendStandingToDefaultAlliances()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage(), if()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCountOnZone(), if()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), Perpetuum.AdminTool, Shutdown(), if()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), OnAmountChanged()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnFlockRemoved(), InterzonePresence(), if(), InterzoneRoamingPresence(), OnPresenceExpired()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), SparkTeleportRepository(), PerpetuumException(), if(), NotImplementedException()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, GateDeployer(), Deploy(), CheckBlockingAndThrow()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), OneTileScannerAmmo, AcceptVisitor()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), OnConnectionCreated(), Init()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), Kill(), IndustrialTurret(), IsHostile(), EjectCargo()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), if(), Perpetuum.RequestHandlers.Zone, Visit()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat(), Update(), PseudoThreat()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, ConvertBack(), LongToForegroundConverter, Convert(), Perpetuum.AdminTool.Common

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), PickRandom(), ZoneFillGroundTypeRandom, HandleRequest()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, lock(), if(), Perpetuum.Tests.Infrastructure, Install()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorLock

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), for(), if(), WriteChar(), WriteHexInteger()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), HandleRequest(), Perpetuum.RequestHandlers, LoadAggregateInfos()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), LazyLookup(), GetEnumerator(), Perpetuum.Collections

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), if(), return(), InitMedicine(), WallHealerDeployer()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, Grid, CalculateGridSize()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), foreach(), SetPauseInFacility(), if()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelTalk()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), foreach(), ItemSupply(), if()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, SetupEffect(), CreateAndConfigureRcu(), if(), Perpetuum.Modules

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, DeclareIdVar(), IfNotExistsInsert()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, SetupEffect(), if(), CreateAndConfigureRcu(), Perpetuum.Modules.RemoteControl

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, if(), GetEpForNpc()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, GetNext(), ISelector

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), DeleteById(), GetAll(), CreateRobotFittingPresetFromRecord()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), Perpetuum.Threading, AnonymousDisposable()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, IRobotTemplateRepository, DeleteByID()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), catch(), Perpetuum.Services.MissionEngine, TestOne()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetWithItems(), GetFromStructure(), if(), ContainerHelper()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), EconomyRepository(), if(), using()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), return(), NormalRoamingPathFinder(), if()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, if(), SetupEffect(), CreateAndConfigureRcu()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), CalculateArmorByPercentage(), OnPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), if(), foreach(), catch()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Log(), ConsoleLogger(), Perpetuum.Log.Loggers

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, BeamPacketBuilder(), Build()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), SystemInfo

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, ToDictionary(), CharacterProfile

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), foreach(), using()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), switch(), foreach()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), ModuloBasedSelector(), Perpetuum.Selectors

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, MissionArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, ChannelListAll(), HandleRequest()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), LockHostile(), IsHostile()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningCycleTimeModifierProperty(), MiningAmmoModifier(), MiningAmmo()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), Enter(), AnonymousState()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, Factory(), if(), Collect()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), OnApplyingEffect(), EffectModule(), if()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, ProximityProbeList(), HandleRequest()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), LongIDGenerator

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), StandingLogEntry, Perpetuum.Services.Standing

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Format(), Perpetuum.Log

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), Remove(), LazyDictionary(), GetEnumerator()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), ComputeChanges()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, Log(), ILogger

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, EnqueuePathFinding(), IPathFindService, Perpetuum.Services.PathFind

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), CreateSparkFromRecord(), Perpetuum.Services.Sparks, Get()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Perpetuum.Services.Sessions, Contains(), Get()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), ProductionDataAccess(), if(), GetDecalibration()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, ToDictionary(), Perpetuum.Groups.Alliances

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ReloadStandingForCharacter()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): Behavior.cs, Behavior(), NeutralBehavior(), PassiveBehavior(), RemoteControlledDroneBehavior()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), foreach(), PseudoThreatManager(), CleanExpiredThreats()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, if(), GetModifiers(), Init()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), if(), foreach()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), MtProductsModule, Perpetuum.Bootstrapper.Modules

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Perpetuum.Zones.Locking.Locks, Build(), TerrainLockParametersPacketBuilder()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, CreateHighScoreFromRecord(), HighScore(), if(), SendHighScoreToPlayer()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), OnNext(), Perpetuum.Services.Daytime

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitLock(), Perpetuum.Zones.Locking, BuildPacket(), VisitUnitLock()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), InitSelector(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), Update(), if()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), foreach(), Trade(), if()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), if(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, ReturnToHomePosition(), if(), WriteLog(), AttackCombatDroneAI()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetPlantsMode

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), using()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetBuildings

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), CalculateValue(), AddProperty()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule, Load()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), if(), ExplosionRadiusProperty(), MissileWeaponModule()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), FleeAI(), StartRetreatPath(), if()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), MarketGetMyItems(), Perpetuum.RequestHandlers.Markets

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, ExtensionPoints, GetNominalExtensionPoints()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, IIDGenerator, GetNextID()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, if(), foreach(), HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter(), Update()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Convert(), IConverter, Perpetuum.Converters

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), Perpetuum.AdminTool.Common, BindingProxy

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, Perpetuum.Units, PropertyOnPropertyChanged(), UnitOptionalProperty()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), Perpetuum.AdminTool.Entities, ParentOf(), CategoryFlagsNode

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties, ArmorMaxProperty()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), GetNextPresence(), for(), NpcReinforcements()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), return(), EndMassProduction(), foreach()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), OnAddItemClick(), Perpetuum.AdminTool.Views

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), Create(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), Add(), WeightedCollection

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), return(), ToInsertString(), Perpetuum

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, Perpetuum.Zones.PBS, HandlePBSEvent()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), using(), OnGathererMaterial(), foreach()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), SparkList(), Perpetuum.RequestHandlers.Sparks

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), StripPartRefKeys(), Build(), Perpetuum.AdminTool.NewRobot

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, CompareTo(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, ToString()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, return(), for()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, ConnectionActivity(), Perpetuum.Network, IsSilentForLongerThan(), Touch()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), Perpetuum.Zones.PunchBags, PunchBag

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneSelfDestruct()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), Perpetuum.Services.Sessions, if()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), Perpetuum.Services.Sessions, HasFreeSlot()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), if(), catch()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, ZoneServerMessage, HandleRequest()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetLayerByType(), Perpetuum.Zones.Terrains, GetMaterialLayer(), Terrain

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, Extension(), using(), HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), OnPropertyChanged(), TryAdd(), if()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, CharacterSetHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest, switch()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), GetIntrusionStabilityLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, GetLineOfSight(), IUnitVisibility, Perpetuum.Units

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, switch(), DefaultLogEventFormatter, Format()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), OnUpdating(), if(), Perpetuum.Zones.Terrains

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEnums

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), foreach(), if(), OnRemoved()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), if(), FreeRoamingPathFinder(), catch()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), ChannelSetPassword(), Perpetuum.RequestHandlers.Channels

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelMyList()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantSpeed

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadAllPackagesAsync()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), MiningLogHandler(), foreach(), if()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, GetAll(), PerpetuumException(), VolunteerCEORepository(), if()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, HandleRequest(), ProductionRepairQuery(), Perpetuum.RequestHandlers.Production

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), if(), return(), BuildConstructionAmmoLoot()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, catch(), GetDictionary(), Perpetuum, ICustomDictionary

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), DrawRamp(), foreach(), for()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, ToDictionary(), if(), GetCapacityInfo(), IsEnoughCapacity()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine, ToDictionary()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), Perpetuum.Zones.PBS, PBSEventArgs()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), SendProgressToPlayer(), if()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), PBSEgg(), DoSummon(), if()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, BufferedLogger(), Dispose(), Perpetuum.Log.Loggers, Log()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Stop(), Perpetuum.Zones.Terrains, Factory()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), ISapAttackersRepository

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), OnAction(), if(), Perpetuum.Zones.PBS

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AddProperty(), AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), if(), CheckAccess(), ContainerAccessChecker()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), Perpetuum.Services.Relay, ILoginQueueService

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), if(), VolunteerCEOService(), GetExpiredVolunteers()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, ICorePumpHandler, Perpetuum.Zones.PBS, TransferToConnections(), AddToDictionary()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), foreach(), GetAlliedTurretsByPlayers(), Perpetuum.Zones

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, BuildCommand(), Perpetuum.Accounting

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, Perpetuum.Zones.Effects, OnRemoved()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), foreach(), ArtifactLootItems()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, IPendingChange, ToSql()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), WriteHarvestLogToSql(), HarvestLogHandler(), if()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), InformAffectedCharacters(), foreach(), GiveExtensionPointsToAccounts()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), Perpetuum, return()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountList()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, AccountGetTransactionHistory(), HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), if(), Perpetuum.EntityFramework, OnPropertyChanging()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, Update(), CleanUpPayingCustomersService

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): IntRange.cs, if(), return(), Perpetuum, GetHashCode()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), ToMaterialType(), Perpetuum.Zones.Terrains.Materials

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), Create(), OnDispose(), OnCompleted()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, if()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCancelEnterQueue

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), if(), AcceptVisitor()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnRepair(), OnAction(), if(), switch()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, HandleRequest(), Perpetuum.RequestHandlers

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), if(), Perpetuum.AdminTool.Entities, while()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), if(), while(), using()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), IDataRecordStepper, Perpetuum.Data

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap(), DisplaySpots()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), OnPropertyChanged(), TotalOut()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, AmmoProperty(), CalculateValue()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, CorporationAlias(), ToDictionary()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), PerpetuumException()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneRemoveObject()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), Perpetuum.Items.Templates, OnValidate(), OnBuild()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), OnValidate(), OnBuild(), if()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), _characterFactory(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), Perpetuum.Tests.Infrastructure, PerpetuumStaticsFixture()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Contains(), Add(), Get()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, SparkTeleport, ToDictionary()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), SaveMineralNode()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), ToInactiveAI(), Exit(), WriteLog()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Post(), Perpetuum.Network

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices, HandleRequest()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationApply()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListApplications, HandleRequest()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, using()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), AnonymousEnlistmentNotification(), Create(), _onRollback()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, Perpetuum.RequestHandlers, using(), PerpetuumException(), HandleRequest()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), return(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), Perpetuum.EntityFramework, IDynamicProperty

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using(), foreach()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), foreach(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, HandleRequest(), TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), if(), foreach(), GetEnumerator()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), LiquidLayer()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAccessLevel(), Get(), Delete(), GetAll()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, ToSql()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, foreach(), catch(), if(), OnIsLoadingChanged()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), if(), SendWelcomeMail(), SendMail()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, IConvertible, ConvertTo(), Perpetuum.Converters

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), HandleRequest_old(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), ExtensionLearntList, Perpetuum.RequestHandlers.Extensions

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, HandleRequest(), EPBonusEvent(), Perpetuum.RequestHandlers

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, ICoreRecharger, RechargeCore()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), GetNextID(), Perpetuum.IDGenerators

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ProductionItemInfo(), ToDictionary()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, if(), CreateBeams(), CreateDebugBeam(), CreateBeam()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), CorporationApplication(), ToDictionary(), GetAllByCorporation()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Upsert(), Perpetuum.Services.EventServices

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), foreach()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, if(), foreach(), OnBuild()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, SignInRequestHandler(), LoadAccount(), HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), Perpetuum.Deployers, GetDeployerItemDefinition()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, Roll(), PinToString()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog(), HandleRequest()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, ToDictionary(), EffectInfo(), Perpetuum.Zones.Effects

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), foreach(), GetResearchLevel(), if()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, PathFindInfo(), HomePathFindInfo(), Perpetuum.Services.PathFind

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), using()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), Perpetuum.Accounting, AccountTransactionLogEvent()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterCorrectNick()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), if(), ProcessCreditQueue(), AccountCreditHandler()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, if(), RequiresGameRootFactAttribute()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), if(), GetZone(), ContainsZone()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), Perpetuum.Zones.PBS, CreateDeployableItem()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), MailList, Perpetuum.RequestHandlers.Mails

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, SendPackets(), foreach()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentRegisterSet

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceList, HandleRequest()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), ProductionForceEnd(), Perpetuum.RequestHandlers.Production

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetMyInfo

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword(), HandleRequest()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, GetOrThrow(), Perpetuum.Robots, Build()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), GetProbability(), if(), OnTargetScanned()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), SetWithAbsoluteExpiration(), Set(), return()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), GetPropertyModifiers(), Perpetuum.Items

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, Compute(), IEquipmentSetBonusCalculator

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Contains(), ToArea(), Position(), Diagonal()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), Perpetuum.Services.Trading, ToDictionary(), ItemTradeInfoBuilder

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Combine(), Perpetuum.Items.Extensions, PropertyModifierCollection()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), Perpetuum.AdminTool.Editing, ExecuteAsync()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterGetNote, HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), foreach(), DrawEntriesOnBitmap(), if()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, Activate(), EPBoost

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), IsHostile(), if(), CombatDrone()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, CharacterCorporationHistory

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, SiegeHackModule(), OnAction()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), foreach(), Start(), Perpetuum.Zones.Movements

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetItem(), SetInvolvedCorporation(), SetCorporation()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, ToString(), Perpetuum.Collections.Spatial, Cell()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), AlarmStart, Perpetuum.RequestHandlers.Zone

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinList(), HandleRequest()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Perpetuum, Find()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Perpetuum.EntityFramework, Visit()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, Perpetuum.Zones.Training.Reward, GetAllRewards()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_recalculation_runs_inside_a_transaction(), Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), AddChassisBonusAsync(), if(), AddRobotTemplateMergeAsync()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Perpetuum.Builders, Build()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, ILayerAction, Perpetuum.Zones.Terrains, Execute()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), ZoneEnvironmentHandler(), CollectEnvironmentFromPosition(), for()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), SocialGetMyList, Perpetuum.RequestHandlers.Socials

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, ChannelRemoveBan(), HandleRequest()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), Perpetuum.Zones.Environments, EntityEnvironmentDescription(), ConvertTilesToList()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, foreach(), if()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, CombatLogHelper(), GetUnitInfo()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, Perpetuum.Services.EventServices.EventMessages, EventMessageSimple(), GetMessage()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), OnProcessReceivedRawData(), OnProcessOutputPacketData(), Perpetuum.Network

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, Update(), CreateUpdatePacket(), getWeatherState()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ServerInfoSet()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), FilterWhoBlockedMe(), Perpetuum.Services.Social

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), if(), TryGetPlayer(), GetPrimaryLockedTileOrThrow()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayClose()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, ProductionServerInfo(), HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetThresholds(), Init(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), if(), for()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), CharacterSocial(), if()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels, SendNewPlayerTutorialMessage()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), switch(), if()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), GetAll(), if()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, if(), while(), Clear()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), QuadTree(), Add()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, Equals(), GetHashCode()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), SteamListAccounts(), CreateNewSteamAccount()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Log(), Warning()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), CheckDeploymentAndThrow(), MobileStrongholdTeleport()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), OnCompleted(), EnlistVolatile()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, ToDictionary(), CorporationDescription, Perpetuum.Groups.Corporations

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), Enter()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnPickAttributeClick(), OnRemoveStatClick()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), IndustrialTarget(), OnIndustrialValueUpdated()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), while(), FlockRepository()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), PickAttributeLeg_Click(), if()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), OnPropertyChanged(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, if(), Get(), CreateAccountFromRecord()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, EXISTS(), COUNT(), new()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByCharacter(), IsOnline(), GetByAccount()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), NPCCheckCondition, Perpetuum.RequestHandlers.Zone

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), BarrierInfo(), CalculateBarrier()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Zones.LandMines

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), ToAggressorAI(), StationaryIdleAI()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, ItemShopEntry(), if(), PerpetuumException()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), GameTimeService(), RefreshCurrentDayTime()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), Select(), CorporationData()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, Perpetuum.Tests.Integration.Infrastructure, TryLoad(), catch()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), RobotTemplateUpdate(), PerpetuumException()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitLayer(), VisitOreLayer(), VisitMineralLayer()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), if(), CharacterSelect()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), CreateItem(), ItemHelper()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), CreateStateMessageBuilder(), SendStateToAll()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), TradeItem(), Visit()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition(), IsPresenceInSpawningState()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), ToString(), OnPropertyChanged()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), Visit(), if()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), CellCoord(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), GetPropertyModifier()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), WeatherInfo(), if()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), if(), GetAffectedTargetsRecursively()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), foreach(), Perpetuum.AdminTool.Editing

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), OnThreatUpdated(), Hostile()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, if(), BaseReown(), ReownDefaultStructure()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), SetupEffect(), if()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures, Generate()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), if(), foreach()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), SetAmmo(), if()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, TechTreeNode(), Equals(), if()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), foreach(), catch()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), DateTimeRange(), if()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), foreach(), RebuildAmmoPicks()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), ProcessDecorator(), TimedProcess()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), ToDictionary(), if()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), SpawnRift(), StrongholdRiftManager()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), RandomWalkableAroundPositionFinder(), if()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), ModuleProperty(), if()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), if()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), DoConstruct(), ConstructionModule()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), ToAggressorAI(), if()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), IsPassed(), ShiftedConsumerTimer()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), UnitScanner(), Visit()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), if(), AddEffectModifier()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), SensorDampenerModule(), if()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, if(), PickCalibrationAttribute_Click(), PickPrototypeAttribute_Click()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), if(), foreach()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), Perpetuum.RequestHandlers, GetItemSummary

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesSearch

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), if(), WriteEnvironmentToSql()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), RefreshAvailableMaterials(), OnPropertyChanged()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), PBSReactor(), if()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), RobotTemplate(), foreach()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, RiftsModule, Load()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), PerpetuumException(), ExtensionResetCharacter()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, SilentFor(), while(), if()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), GetGangMembers(), SendPacketToGang()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), Perpetuum.Groups.Gangs, foreach()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Start(), Update()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, OnIsLoadingChanged(), catch(), foreach()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), RefreshDerivedAsync(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), Equals(), SessionID()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, IPathFindInfo, Perpetuum.Services.PathFind

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), if(), MobileWorldTeleport()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), foreach(), if()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), return(), HybridRobotBuilder()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), RetreatCombatDroneAI(), if()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners, if()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), RepathToTarget(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), ChassisBonusRow(), NewRobotRepository()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), PackageUsageRow(), while()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), OnChanged(), Equals()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), IsInLineOfSight(), OnDebugLOS()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), AppendTo(), VisitTerrainLock()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), if(), Equals()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, if(), SentryTurret(), IsHostile()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), PersistentArtifactGenerator(), if()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, Perpetuum.Units, CoreRecharger

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), IntRange(), Equals()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), OnFlushing(), Flush()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), Visit(), ProductionComponentCollector()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensusTests(), StaleOnlineFlagCensus()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2683 - "File (Community 2683)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, ZoneExitType.cs, Perpetuum.Zones

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2706 - "Entity (Community 2706)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, Perpetuum.Host.Requests, RequestHandlerFactory.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, AddProperty(), SupportRemoteControllerModule()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), AddProperty()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, Perpetuum.Services.Channels, PresetChannelRoles.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, CharacterSocialExtensions.cs, Perpetuum.Services.Social

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): EventType.cs, Perpetuum.Services.EventServices, EventType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, SentryTurretRetreatAI(), if()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneType.cs, ZoneType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2733 - "File (Community 2733)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

