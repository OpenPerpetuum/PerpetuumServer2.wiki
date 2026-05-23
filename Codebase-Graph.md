# Graph Report - src  (2026-05-23)

## Summary
- 19777 nodes · 33450 edges · 2594 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `LootItemRepository` - 3 edges
2. `UnstackAmount` - 3 edges
3. `ILootItemRepository` - 3 edges
4. `PackItems` - 3 edges
5. `RelocateItems` - 3 edges
6. `TrashItems` - 3 edges
7. `SetItemName` - 3 edges
8. `ListContainer` - 3 edges
9. `UnpackItems` - 3 edges
10. `IWeatherService` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, EPBonusSet(), CountOfPlayers(), TestMissions(), SpawnRelic(), MovePlayer(), ListRifts(), JumpTo() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, WriteRobotComponent(), WriteModule(), Visit(), using(), CalculateValue(), Build() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteAllTargetsToSql(), TryAdvanceTargetGroup(), while(), SetIssuerCorporationAndAllianceByLocation(), SetIssuerCorporationAndAllianceByConfigMission(), ReadTargetsInProgressSql(), ResolveLocationsOnAllTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, AddExtensionPointsBoostAndLog(), CheckNextAvailableUndockTimeAndThrowIfFailed(), AddToWallet(), CheckLearnedExtension(), CleanGameRelatedData(), CheckNickAndThrowIfFailed(), CheckPrivilegedTransactionsAndThrowIfFailed() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, AcceptVisitor(), ApplyTeleportSicknessEffect(), ApplyInvulnerableEffect(), ClearStrongholdDespawn(), CreateCombatLogger(), CheckDockingConditionsAndThrow(), catch() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, Log(), KillRandomTarget(), LockUnitRandomTarget(), FindArtifactRandomTarget(), DrillMineralRandomTarget(), FetchItemRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, ListPreviousAliases(), IsNameOrNickTaken(), WriteValueToDb(), WriteRoleHistory(), WriteRenameHistory(), ToDictionary() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, ResetOwner(), Remove(), RemoveFromZone(), OnUpdate(), OnCanApplyDespawnEffect() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, SummonEggEventInfo(), SubmitItemZoneTarget(), SendReportToMissionEngine(), ScanUnitZoneTarget(), ScanUnitEventInfo(), ScanMaterialZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadValueAsArray(), ReadPositionArray(), ReadDate(), ReadColor(), Read(), Point() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AccountTransactionLogEvent(), AccountManager(), GetBoostedExtensionPoints(), GetActiveCharactersCount(), GetDeletedCharacters(), GetDailyPointsSum() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, Factory(), CreateTerrainNotifier(), EnqueueLayerUpdates(), OnNext(), OnDispose(), HandleUseItem(), HandleTakeLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, UseSwitchMissionTarget(), UseItemsupplyMissionTarget(), SubmitItemMissionTarget(), SpawnItemRandomTarget(), ReachPositionMissionTarget(), RandomPointMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, InitCorporationLeave(), InformCorporationMemberTransferred(), if(), ICorporationManager, AddInvite(), CleanUpCharacterLeave() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, StartCPRGForge(), ProcessConnectionInfo(), PrepareResearchKitMerge(), EndProduction(), EndCalibrationProgramForge(), GetMaterialExtensionBonus() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, IsOfflineOnReinforce(), IsBaseOrEgg(), IsExpiringBaseOrEgg(), LazyInitConstructionRadiusByEgg(), LazyInitBlockingRadiusByEgg(), GetMinimalDistance(), GetLootFromCapsule() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetSourceTargetForSecondaryAndSolve(), GetSourceTargetForPrimaryDefinition(), GetSourceTargetForPrimaryAndSolve(), GetRandomNpcMinimum(), AcceptVisitor(), CheckMineralAsPrimaryDefinition(), CheckIfLinksAreScaled() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnershipPrivateInfo(), GetSAPInfoDictionary(), GetOwnershipInfo(), GetIntrusionSiteStability(), GetIntrusionEffectLog(), GetIntrusionSiteInfo(), GetIntrusionProductionLog() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, StartCalibrationProgramForge(), return(), ScaleComponentsAmount(), select(), while(), using(), Update() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Init(), IReinforceState, IncreaseReinforceCounter(), OnUnitPropertyChanged(), OnOrphanedStateChanged(), OnUnitDamageTaken() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_SubmitItem(), AdvanceTarget_ScanUnit(), AdvanceTarget_ScanMineral(), AdvanceTarget_ScanContainer(), SendTargetStatusToGangOnCommitted(), SendTargetStatusToGang(), SendTargetStatusToGangAsync() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, return(), ListMissionTypes(), LookUpGrindAmount(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, while(), TryGetMissionById(), TryGetAgent() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_lock_unit(), Visit_MissionTarget_find_artifact(), Visit_MissionTarget_harvest_plant(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_reach_position(), Visit_MissionTarget_research() (+32 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, foreach(), DoCleanUpWork(), DoExplosion(), return(), PBSDockingBase(), Perpetuum.Zones.PBS.DockingBases (+30 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (38): Market.cs, AutoProcessSellorders(), AddCategoryToMarket(), AddOtherStuffToGammaMarket(), AddDevItemsToMarket(), GetMaxSellOrderCount(), GetMarketTaxRate(), GetMaxBuyOrderCount() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, IsTileChange(), IsNeighbouring2DInt(), IsValid(), IsInRangeOf3D(), GetTwentyFourNeighbours(), GetWorldPosition(), IsEqual2D() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, catch(), AmmoUnloadState(), AmmoLoadState(), CheckCore(), CreateFromCurrentAmmo(), DecreaseCore() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, OnMissionFailure(), InitSearchOrigin(), MissionInProgress(), InitStaticInfos(), SetSuccessToMissionLog(), select(), SendZoneAdvanceGroupOrder() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotInventory(), CreateComponents(), CamouflageUpdate(), ComputeHeight(), FullCoreRecharge(), FullArmorRepair(), FindModuleByCategoryFlag() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnProcessOutputRawData(), OnDisconnected(), OnDataReceived(), OnCharacterSelected(), SendMessage(), Send() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, BreakConnection(), AttachConnection(), DebugInfo(), CollectNodes(), ContainsConnection(), IPBSConnectionHandler (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, ModifyWithRecord(), MakeName(), MissionTargetInProgressFactory(), MissionTarget(), AddParametersToArchive(), AcceptVisitor(), CreateTargetInProgress() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateControlFlagMap(), action(), CreateBlockingMap(), CreateWallPlaces(), CreateWallMap(), CreateStructuresMap(), CreateSlopeBitmap() (+24 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, if(), IConfigurablePortal, IDespawningPortal, AcceptVisitor(), IsUsageExceeded(), IsHostileFor() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, AcceptVisitor(), OnEffectChanged(), OnDamageTaken(), LookingForMiningTargets(), LookingForHarvestingTargets(), Perpetuum.Zones.NpcSystem, OnUnitLockStateChanged() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): Mill.cs, using(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), GetMaxRounds(), GetMaterialExtensionBonus(), GetAdditiveComponentForTime(), GetLinesList() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetMarketOrThrow(), GetOwnerRefundMultiplier(), GetMarket(), OnDeleteFromDb(), LeaveChannel(), JoinChannel() (+23 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, CreateCalibratedLine(), CheckOwner(), CountLinesForCharacter(), ExtractCalibrationProgram(), DeleteAllByFacilityEid(), DecreaseRounds(), DeleteById() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (30): SeasonService.cs, SeasonService.cs, AnnounceDailyPool(), ActivityTypeName(), AnnounceLeaderboard(), DeliverTierReward(), DeliverLeaderboardReward(), DailyPool() (+22 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendDouble(), AppendBool(), AppendArea(), AppendStream(), AppendPoint(), AppendPosition(), AppendObject() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, DegradeIntrusionProductionStack(), CheckIntrusionStartTimeAsync(), CleanUpIntrusionProductionStack(), ProductionStabilityLoss(), ProductionStabilityGain(), ProcessStabilityChange(), WriteNextIntrusionStartTimeToDb() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ToString(), SetConnected(), GetFacilityInfo(), GetFacilityBonus(), EndProduction(), GetShortenedProductionTime(), GetPercentageFromAdditiveComponent() (+21 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, DisableFacility(), EnergyStateFactory(), CreateWarmUpEnergyState(), GetFacilityType(), GetConnectedDockingBase(), GetDebugInfo() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (28): SeasonRepository.cs, InsertTierClaim(), GetParticipantRankings(), GetTiers(), InsertRedeemableItems(), MarkLeaderboardDelivered(), MarkObjectiveBonusAwarded(), InvalidOperationException() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignments(), CancelWaitingTransportAssignment(), CharacterDeleted(), GetByContainer(), GetAssignmentCount(), GetAverageTimeInPast20Days(), DeliverTransportAssignmentAsync() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, Insert(), if(), GetOrdersToCleanup(), IMarketOrderRepository, Delete(), CreateMarketOrderFromRecord() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, OnLockError(), LockHandler(), IsLocked(), IsInLockingRange(), if(), GetPrimaryLock() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, SubmitItemMissionTarget(), SpawnItemMissionTarget(), ScanUnitMissionTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetRunsOnZone() (+20 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, SendInsuranceList(), PayOut(), Perpetuum.Groups.Corporations, RemoveMember(), GetVoteEntries(), GetOrThrow(), GetVote() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnUpdate(), OnEnterZone(), OnInsertToDb(), OnDead(), ICharactersRegistered, IsRegistered(), Init() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TakeOver(), SetOnlineStatus(), SendNodeUpdate(), SetReinforceOffset(), TryCollectCoreConsumption(), ForceDailyOffset() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, lock(), if(), GetTargetInProgress_and_missionInProgressByTargetType(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, not(), NpcGotKilledInAway() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, Disconnect(), CancelLogout(), catch(), HandleLogout(), HandleClientUpdate(), HandleClosingSocket(), LogoutRequest() (+19 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Character.cs, GetSocial(), GetExtensionsBonusSummary(), GetPrivateCorporation(), GetPlayerRobotFromZone(), GetExtensions(), GetCurrentZone(), GetExtensionBonusWithPrerequiredExtensions() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetAdditiveComponentForMaterial(), GetAdditiveComponentForTime(), foreach(), GetFacilityInfo(), OnDeleteFromDb(), GetSlotExtensionBonus() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, AddUnit(), OnGangMemberJoined(), OnConnectionAccepted(), OnGangDisbanded(), OnGangCreate(), LoadUnits(), GetPlayer() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, UnRegisterCharacterFromDocument(), RegisterCharacterToDocument(), RemoveViewer(), RemoveFromAllDocuments(), GenerateResultFromDocuments(), GetAmountByType() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Container.cs, UnstackItem(), ToDictionary(), TraverseForStructureRootEid(), TrashItems(), SetItemName(), RemoveItemByDefinition(), SelectDamagedItems() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, StartBulletin(), UpdateEntry(), ToDictionary(), return(), Perpetuum.Groups.Corporations, InsertEntry() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertGenxyString(), ConvertExpandoObject(), ConvertDecimalArray(), ConvertDictionary(), ConvertDateTime(), ConvertByteArray(), ConvertColor() (+18 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, SpawnPortal(), NpcBossInfo(), HandleBossOutpostDeath(), GetNextSpawnTime(), HandleBossOutpostAggro(), if() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, LoadReservedItems(), PerpetuumException(), return(), Perpetuum.Services.ProductionEngine, InsertProductionInProgess(), GetResultingAmount(), GetRunningProductionsByFacilityAndCharacter() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SAP.cs, IsHostileFor(), IncrementPlayerScore(), IncrementScore(), IntrusionCorporationScore(), GetPlayerInfo(), BuildSAPInfoPacket(), GetCorporationScores() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, TryParseHHmm(), Next(), BuildSeasonScript(), Finish(), Back(), AddObjectiveRow(), AddLeaderboardRow() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): Entity.cs, ToString(), SetMaxHealth(), switch(), ToDictionary(), Save(), Perpetuum.EntityFramework, RemoveChild() (+17 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromSecondaryLink(), SetTargetPosition_RandomTarget(), TryCopyQuantityFromPrimaryLink(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetPrimaryDefinitionFromItemPools(), SetDefinitionAsMineralFromPool(), SetDefinitionAsPlantMineralFromPool() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SetPrimaryDwellTime(), RunModules(), SelectPrimaryTarget(), SetLock(), Perpetuum.Zones.NpcSystem.AI, if() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, FindMissionInProgressByMissionGuid(), DecreaseBonus(), Factory(), CollectRunningGangMissions(), MissionBonus(), GetRunningMissionsInfo(), GetOrAddMissionBonus() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): ChannelManager.cs, UnBan(), SetTopic(), SetPassword(), Talk(), SessionOnCharacterSelected(), Perpetuum.Services.Channels, OnSessionAdded() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, using(), while(), ScanZone(), ProcessPlants(), PopulateZone(), ResetState() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), SetReinforceHandler(), ToDictionary(), SetOnlineStatus(), SaveHelpersToDb(), Perpetuum.Zones.PBS (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, UpdateTopic(), PerpetuumException(), Perpetuum.Groups.Corporations, ToDictionary(), InsertVote(), GetVotesByGroup() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, WeaponModule(), VisitTerrainLock(), UpdateProperty(), using(), VisitLock(), GetDamageBuilder() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, switch(), SendDrawFunctionFinished(), while(), PlaceOneType(), IsKeepDistance(), MakeASnapshot() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), SetSpawnDelay(), SpawnState(), SpawnFlocks(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, OnExit() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionUpdateOnTileChange(), IsMissionTargetLoadedForPositionAndDefinition(), MissionNew(), MissionAdvanceGroupOrder(), while(), TryGetLinkedTargetOrder(), ResetMissionHandler() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, UpdateAllProperties(), RobotComponent(), Update(), ToDictionary(), MakeSlotFree(), IsUsedSlot(), IsValidSlotTo() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, foreach(), FillModuleActivators(), FindNewAttackPositionAsync(), FindNewAttackPosition(), IsAttackable(), GetPrimaryOrMostHatedHostile(), InitSelector() (+15 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, ToDictionary(), SetLogging(), SetHangarAccess(), switch(), Perpetuum.Groups.Corporations, GetHangarStorage(), GetCorporation() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, InitLoadFacilities(), GetFacility(), foreach(), if(), RemoveFromRunningProductions(), RemoveFacilityFromCache(), ProcessProductionsAsync() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, OnDecrease(), InitValus(), MineralNodeEventHandler(), MineralNode(), HasValue(), GetOffset() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, GetDebugInfo(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), foreach(), catch(), ApplyEffect(), Perpetuum.Zones.PBS.EffectNodes (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, SendAmmoUpdatePacketToPlayer(), OnError(), Perpetuum.Modules, OnUpdateProperty(), ForceUpdate(), GetBeamType(), GenerateHeat() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), ResearchQuery(), ResearchLab, ReturnReservedItems(), RealMaxSlotsPerCharacter(), OnDeleteFromDb(), MoveItemsToStorage() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): IChannelManager.cs, IChannelManager.cs, GetChannelByName(), DeleteChannel(), GetBannedCharacters(), GetAllChannels(), JoinChannel(), GetPublicChannels() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): Player.cs, RemoveInvulnerableEffect(), SaveCombatLog(), Reload(), ResurrectAndLoseCargo(), ApplySyndicateAreaEffect(), ApplyPvPEffect(), ApplySelfTeleportEnablerEffect() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, Init(), MarketHandler(), in(), InsertAveragePrice(), HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades() (+14 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), Perpetuum.Services.Insurance, RemoveAll(), select(), IsPrivateInsured(), InsuranceInfoRecordToDictionary(), InsuranceList() (+14 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, AddUpdateInfo(), AreaUpdateInfo(), Dispose(), CreateUpdatePacket(), TileUpdateInfo(), TerrainUpdateInfo() (+14 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, CreateWarmUpEnergyState(), CoreStateBase(), AddToDictionary(), CreateActiveEnergyState(), ActiveRawCoreState(), Perpetuum.Zones.PBS, Init() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, MissionAdministrator(), LoadMissionBonuses(), RemoveCollector(), MissionExpireCycle(), CheckBonusExpire(), CacheRunningMissions(), catch() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, updater(), while(), UpdateNatureCube(), action(), ForEachAreaInclusive(), CountPlantsInArea(), ForEachAll() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, switch(), SetTriggeredMissions(), InitMissionConstants(), if(), InitGeoscanDocuments(), InitArtifactInfos(), GetAmountPerCycleByMineralDefinition() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, UnlockEpAndReset(), PackageGenerateAll(), InsertPenaltyPoint(), LogTransaction(), InsertExtensionRemoveLog(), AddExtensionPointsSpent() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, using(), RemoveFromZone(), Perpetuum.Zones.PBS, TakeOver(), ModifyConstructionLevel(), IsConstructionUp(), Init() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), ComputeHeight(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), CreateWithRandomEid(), AcceptVisitor(), OnPropertyChanged(), GetPropertyModifier() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): SeasonDetailViewModel.cs, SeasonDetailViewModel(), SaveGeneral(), RemoveTier(), RemoveLeaderboardReward(), QueueSaveTier(), RemoveObjective(), QueueActivityRateSave() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCategoryInventory_Click(), PickCategoryHead_Click(), PickCategoryLeg_Click(), PickCalibrationCategory_Click() (+13 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SpreadAssistThreatToNpcs(), Perpetuum.Units, KillAll(), SendPacketToWitnessPlayers(), IsPlayer(), GetTransmitRadius(), IsPlaceableOutsideOfDockingbaseRange() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (20): Channel.cs, Equals(), CheckPasswordAndThrowIfMismatch(), CheckRoleAndThrowIfFailed(), CreateNotificationMessage(), SendAddMemberToAll(), Perpetuum.Services.Channels, IsOnline() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), Update(), ToRetreatCombatDroneAI(), UpdateHostile(), ToEscortCombatDroneAI(), SelectPrimaryTarget(), ReturnToHomePosition() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, ToDictionary(), SetOnlineStatus(), SendNodeUpdate(), TakeOver(), OnUpdateToDb(), OnEnterZone(), OnDead() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, ResetLocks(), SetPrimaryLock(), Perpetuum.Robots, SubscribeLockEvents(), CancelLock(), AddLock() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, MissionHelper, InsertMissionTargetTypeToSql(), InsertDynamicArtifacts(), MissionAdvanceDockInTarget(), GetStandingData(), FindMissionOwnerByGuid(), ForEachTargetDoSomethingByType() (+12 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToString(), TakeCollateral(), ToPrivateDictionary(), ToDictionary(), SendDeliveryMessage(), RetrieveToBasePublicContainer(), SendCommandWithTransportAssignmentsAndContainer() (+12 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), Clone(), Commit(), CheckKillDistance(), action(), GetNewPlantRule(), Equals() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): Mission.cs, ToString(), ToDictionary(), RandomMission(), GetMissionAverageSeconds(), foreach(), GetHitMitigationBonus(), GenerateMyDictionary() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), PutLoots(), PinCodePacketBuilder(), CanRemoveIfEmpty(), Build() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), StackMany(), UnpackMany(), Unpack(), Perpetuum.Items, Initialize() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, ProcessReleasedChannels(), ReleaseRemoteChannel(), UseRemoteChannel(), Update(), HasFreeBandwidthFor(), if() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), while(), SendToAll(), SendToCharacters(), SendToCharacter(), SendToAccount() (+11 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, UnixTimeStampToDateTime(), SteamEncryptedAppTicket_GetUserVariableData(), SteamManager(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_BUserIsVacBanned(), SteamEncryptedAppTicket_BUserOwnsAppInTicket() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, Factory(), CanKick(), CanSetRole(), CompareGang(), ToString(), GetMembers() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, using(), switch(), OnAction(), OnGathererMaterial(), Perpetuum.Modules, if() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, IsGoodHighwayTarget(), OnConnectionDeleted(), OnDead(), OnConnectionCreated(), AcceptVisitor(), GetOutgoingLiveSegments(), CreateWarmUpEnergyState() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, while(), UpnpNatDevice(), UnregisterMapping(), ToString(), RegisterMapping(), Open.Nat.Upnp (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, while(), WaitForLootGenerator(), WritePBSLog(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), foreach(), for() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, LoadDefaultMarketsToDictionary(), MarketHelper(), Perpetuum.Services.MarketEngine, RemoveAll(), GetMarketOrdersCount(), CheckSellOrderCounts() (+11 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, GetPlayer(), DoChange(), EquipChange(), GetContainer(), CheckPvpState(), CheckFieldTerminalRange() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, IsEveryNTurn(), CanHandleMissionEvent(), DropLootFromSecondaryDefinition(), GetAttachedDisplayOrderForContainer(), GetAttachedDisplayOrderForNpc(), AddToDictionary(), AddDirectPresenceToPosition() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, UpdatePresence(), SpawnRandom(), ToString(), Update(), Init(), GetId() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, PlantInfo, IsPlantOnMaximumState(), IsWallInLastFewStates(), Perpetuum.Zones.Terrains.Materials.Plants, if(), HealPlant() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), Strip(), SapStateAnnouncer(), switch(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, UpdatePlayerState(), using(), StrongholdPlayerStateManager(), SendMessage(), SendEntryMessage(), SendRemovalMessage() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithEmpty(), ToOnlineCharacters(), ToClient(), WithException(), ToAll(), Send(), ToAccount() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), ToFixedFloat(), ToByte(), ToBool(), SplitIntoChunks(), RotateRight(), CosineInterpolate() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToDictionary(), Timeout(), SendUpdateToClient(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonus() (+10 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithWinnerCorp(), WithSapEntityID(), StabilityAffectingEvent, WithOutpost(), WithPoints(), WithOverrideRelations() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), WriteAllBytes(), ReadAllBytes(), ToString(), ReadAllLines(), ReadAllText() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), GetByDefinition(), ILootItemRepository, GetAll() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, GetPrimaryTerrainLock(), FillModuleActivators(), foreach(), Exit(), Enter(), BaseAI() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SeedTranslations(), SaveAsync(), Perpetuum.AdminTool.ViewModels, OnCloneHeadChanged(), OnCloneLegChanged(), OnCloneSourceChanged(), OnCloneInventoryChanged() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, LoadMineralNodes(), MineralLayer(), MineralNode(), OnNodeDecrease(), HasMineral(), GetNode(), GetNearestNode() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Update(), UnitDespawnHelper(), TryReApplyDespawnEffect(), ToString(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): Npc.cs, for(), AcceptVisitor(), HandleNpcDeadAsync(), GetTagger(), GetDebugInfo(), HandleNpcDead(), return() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, AStarFinder(), CompareTo(), AStarLimited(), Backtrace(), HasPath(), for() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, for(), Exit(), FindSupportPosition(), FindNewSupportPositionAsync(), ToHomeAI(), SelectSupportTarget(), SnapshotFriendlyPositions() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnWarmUpCycle(), PostCoreSubtract(), OnUpdate(), OnActiveCycle(), if(), DelayedStartState(), GetKickStartCoreRatio() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, if(), HandleRequest(), HandleRespecToken(), HandleServerWideEpBooster(), HandleSparkTeleportDevice(), HandleLottery() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItemRepository, Update(), DeleteAll(), Add(), CreateLootItemFromRecord() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, RealMaxSlotsPerCharacter(), if(), Perpetuum.Services.ProductionEngine.Facilities, QueryPrices(), GetRepairPrice(), GetMaterialExtensionBonus() (+9 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, VisitSingleTileTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope(), VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), GetSlopeFromBuffer(), CalculateSlopeByAltitude(), CheckOneTileForSlope() (+9 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.12
Nodes (17): Container.cs, RemoveItem(), RelocateItem(), RelocateItems(), ReloadItems(), foreach(), CreateAndAddItem(), GetItems() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, UsedImplicitlyAttribute(), Perpetuum, PublicAPIAttribute(), StringFormatMethodAttribute(), ContractAnnotationAttribute(), AspMvcControllerAttribute() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildren_(), GetChildrenCount(), GetFirstLevelChildrenByOwner(), Delete(), LoadByOwner() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, Init(), foreach(), if(), CollectStandingChanges(), CalculateReward(), CalculateAllRewards() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), ReserveComponents_noSQL(), ProductionLogList(), ProductionLogInsert(), ProcessComponentRequirement(), LoadStorageEid(), Perpetuum.Services.ProductionEngine (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), OnAction(), RemoteControllerModule(), Perpetuum.Modules, AddProperty(), AcceptVisitor() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, IsHostile(), IndustrialDrone(), EjectCargo(), if(), foreach(), catch() (+8 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetQuantity(), SetRepackaged(), if(), Build(), AsRepackaged() (+8 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Update(), Perpetuum.Zones.PBS.EffectNodes, OnEnterZone(), OnUpdate(), PBSEffectSupplier, OnConnectionDeleted() (+8 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, foreach(), DoUpdate(), CleanValidSessions(), Equals(), SessionlessPlayerTimeout(), Update() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, MissionProcessor(), catch(), FindMissionInProgress(), if(), SendRunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToDictionary(), ToString(), Factory(), Cancel(), ReturnMarketItem(), MarketOrder() (+8 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (16): Flock.cs, RemoveAllMembersFromZone(), GetSpawnPosition(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, Update(), switch(), ToString() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, RenewMaterial(), GrowPlants(), if(), NatureCube(), KillOnDistance(), ForEachInCube(), CleanPlantOnTile() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnFlockAdded(), foreach(), if(), ExpiringPresence(), RemoveFlock(), OnPresenceExpired() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): Market.cs, InsertVendorSellOrder(), GetDockingBase(), GetTaxChangeLogger(), if(), PayOutToSeller(), MarketTaxHelper(), Market() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_drill_mineral(), Init() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextString(), NextFloat(), NextInt(), NextLong(), NextDouble(), if() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, GetFiles(), IFileSystem, CreatePath(), Exists(), WriteAllBytes(), ReadAllBytes() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LoadNpcLootInfosFromDb(), LoadFlockLootInfosFromDb(), IntrusionLootInfo(), LoadIntrusionLootInfos(), foreach(), CreateNpcLootInfoFromRecord() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DoExtractMinerals(), CheckEnablerEffect(), catch(), CreateBeam(), LargeDrillerModule(), foreach() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), GetNextWave(), OreNpcSpawner(), ComputeFieldPercentConsumed(), CheckReinforcements() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, Perpetuum.Zones.RemoteControl, OnAggression(), OnUpdate(), OnUnitLockStateChanged(), UpdateUnitVisibility(), UpdateVisibility() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ContainsIgnoreCase(), CancelAfter(), string(), Open.Nat.Utils, return(), ReadAsMany(), WhenAll() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, for(), FindRelicPosition(), DoGetRelicListDictionary(), MakeRelic(), if(), GetNextRelicType() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, if(), for(), GenerateNewFlagsMap(), foreach(), CreateAltitudeBitmap(), CreateAndSave(), CreateMissionMapByLevels() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, CreateNewToSql(), WriteBody(), UpdateOwnerToSql(), UpdateValidUntil(), SetRegistration(), Rent(), OnCreateTerraformProject() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetRandomName(), VolumeWrapperContainer, ToDictionary(), AddItem(), CheckSubmitConditionsAndThrowIfFailed(), GetAssignmentInfo(), ClearAssignmentId() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, FromRecord(), CountSelectableByType(), CreateFromSpot(), CountSelectableSpots(), Init(), GetMissionSpotsFromUnitsOnZone(), GetTerminalSpotsFromZone() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, Extract(), DrillMineralEventInfo(), CreateBeam(), catch(), ConsumeAmmo(), using(), UpdateProperty() (+8 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteToken(), WritePosition(), WriteString(), WriteULong(), ToString(), Dispose(), Perpetuum.GenXY (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), ApplyFieldEffect(), foreach(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), SetDespawnTime() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, HandleRequest(), for(), GetSlopeFromBuffer(), foreach(), CheckOneTileBySlope(), while() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): Gate.cs, ToDictionary(), UseItem(), Rename(), Save(), IsHostileFor(), GetDebugInfo(), GetUnitsWithinRange2D() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, GetCurrentWeather(), if(), GetNextWeather(), for(), GetRandomWeather(), WeatherService() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, if(), for(), foreach(), RandomFlockSpawner(), OnFlockAdded(), OnFlockAllMembersDead() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, SparkTeleportHelper(), DeleteAndInform(), GetAllSparkTeleports(), Get(), foreach(), DeleteAllSparkTeleports() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, InitializeComponent(), OnDeleteClick(), OnNewClick(), if(), OnDiscardClick(), while() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendInt(), AppendByte(), Send(), PutInt(), sizeof(), Reset() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfTrue(), ThrowIfNullOrEmpty(), ThrowIfZero(), Equals(), ArgumentOutOfRangeException() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, UpdateProperty(), Perpetuum.Modules, switch(), OnError(), ConsumeAmmo(), OnAction() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetSource(), Perpetuum.Zones.Effects, SetOwnerToSource(), Factory(), WithPropertyModifiers(), WithCorporationEid(), WithCorePerTick() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, IsNickAllowedForPlayers(), IsAttributeName(), IsEmail(), IsIPv4(), Clamp(), AllowAscii() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, return(), ProductionManager(), RemovePBSBase(), RefreshPBSFacility(), if(), AddPBSBase() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnFilterTextChanged(), FlocksViewModel(), MatchesFilter(), catch(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, ReloadAsync() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateLeaderboardReward(), BuildInsertObjective(), BuildUpdate(), BuildInsertTier(), Perpetuum.AdminTool.Seasons, BuildUpdateObjective(), BuildUpsertActivityRate() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, FlushInsertList(), EnqueSuccesLogInfo(), catch(), while(), MissionResolveTester(), RunTestParallel() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), RemoveEffectsByType(), RemoveEffectByToken(), EffectPropertyUpdateHelper, CanApplyEffect(), Apply(), ContainsOrPending() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetActiveSparkId(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark(), DeactivateSpark(), UnlockedSpark(), ResetSparks(), SendSparksList() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): EntitiesViewModel.cs, TranslatedName(), RemoveRow(), TryAddNew(), OpenNewItemDialogAsync(), OpenNewRobotDialogAsync(), OnSelectedCategoryNodeChanged(), OnSelectedRowChanged() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, while(), SetMany(), SetAll(), ToString(), return(), LayerTypeFlags() (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, UpdateState(), Strip(), Perpetuum.Services.EventServices.EventProcessors, switch(), GetNpcName(), HandleMessage(), GetStateMessage() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Perpetuum.Services.Relics, IsSpawnTooClose(), IsValidPos(), MakeRelic(), GetRelicCount(), FindRelicPosition(), GetNextRelicType() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, foreach(), CountNonEnabledDefinitions(), Exists(), EntityDefaultReader(), LoadAll(), GetByEid() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, OnRemovedFromZone(), Perpetuum.Services.Relics, isLifeSpanExpired(), OnUpdate(), ToDebugDictionary(), UpdatePlayerVisibility(), RemoveFromZone() (+7 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CleanupAllAttackers(), CheckMessage(), CheckState(), CheckReinforcements(), GetHomePos(), FindSpawnPosition() (+7 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), foreach(), if(), GetFirstLevelChildren_(), BuildTreeFromList(), Delete() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveDefaultUnit(), if(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitService, ZoneUnitServiceFactory(), RemoveUserUnit() (+7 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ApplyEffect(), ApplyTeleportCooldownEffect(), AcceptVisitor(), ToDictionary(), SetCooldownInterval(), Perpetuum.Zones.Teleporting (+7 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, GetEffects(), foreach(), OnEnterZone(), if(), InitCollection(), Perpetuum.Zones.Effects.ZoneEffects (+6 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), InsertOrUpdate(), GetStandingLogs(), Perpetuum.Services.Standing, InsertStandingLog(), GetStandingForCharacter() (+6 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Perpetuum.Services.Relics, if(), HasPosition(), GetRelicInfo(), Position(), GetRate() (+6 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetStationService(), GetPublicCorporationHangarStorage(), GetMarket(), GetProductionFacilities(), GetPublicContainer(), Perpetuum.Units.DockingBases, LoadUnit() (+6 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, RemoveMember(), OnGangMemberRemoved(), Perpetuum.Groups.Gangs, PerpetuumException(), JoinMember(), GangManager() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, GetByName(), Get(), Exists(), GetByEid(), EntityDefault(), TryGet() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), return(), GetHashCode(), FindPath(), FindPathAsync(), RegisterDebugHandler() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), ResolveTemplateName(), ResolveEntityName(), RobotTemplateRelationsViewModel(), RemoveSelected(), catch(), ReloadAsync() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsMember(), GetOrThrow(), IsCorporationMember(), GetCharacterMembers(), if(), DefaultAlliance (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), GenerateName(), AcceptVisitor(), catch(), FieldTerminal(), ToDictionary() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Egg.cs, AcceptVisitor(), RemoveFromZone(), EndProgressBar(), Perpetuum.Zones.Eggs, OnUpdate(), Egg(), SendBeamToPlayer() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, PerpetuumException(), SimpleTileTerraformingOperation(), TerraformMultiModule(), switch(), Perpetuum.Modules.Terraforming, if() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnFilterTextChanged(), catch(), MatchesFilter(), NpcLootViewModel(), SuggestNextDefinition(), TryAddNew(), SaveAll() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, AddProperty(), UpdateCleanDamages(), WeaponAmmo, UpdateAllProperties(), ModifyOptimalRange(), GetPropertyModifier() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SampleDecorEnvironment(), IDecorHandler, Perpetuum.Zones.Decors, InsertDecorSql(), DrawDecorEnvironment(), DeleteDecor() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SelectTypeByZones(), Factory(), Perpetuum.Zones.Teleporting, if(), Build(), UseTimeout(), SetListable() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, while(), OnVmPropertyChanged(), TranslationsView(), Perpetuum.AdminTool.Views, OnSaveClick(), OnReloadClick(), OnAddLanguageClick() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, ModuleData, for(), CategoryFlagsMask(), TrySerialize(), ToInt(), while(), ReadModules() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, if(), GetFlocksForPresenceLevel(), IEscalatingPresenceFlockSelector, IEscalatingFlocksReader, GetMaxLevelForPresence() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Init(), SpawnFlock(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), GetSummonerPlayer(), CreateWaveState() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectChanged(), Enter(), OnApplyEffect(), if(), Init(), RemoveCurrentEffect(), SaveToDb() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, ToAggressorAI(), Update(), ToHomeAI(), SelectScreenFriendly(), IsAtScreenTarget(), IsValidCoverPosition(), FindScreenPath() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, CreateRelicInfoFromRecord(), GetFaction(), GetEP(), GetByNameFromDB(), GetByIDFromDB(), SetPosition() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, return(), switch(), Perpetuum.Groups.Corporations, AddNewCharacter(), AddMember(), DefaultCorporation() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, LoadFlocks(), IGrowingPresence, if(), InitStateMachine(), GrowingPresence() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, for(), AcceptVisitor(), Delete(), if(), GravelLayer(), GravelConfiguration() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, CreateItems(), Activate(), LoadRedeemableItemById(), GetMyRedeemableItems(), GetNonRedeemedCampaignIds(), ListGoodiePacks(), GetGoodiePacks() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, switch(), KeepOutDist(), MineralNodeGeneratorBase(), NormalizeNoise(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, CreateMineralNode(), IsValid() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): MainViewModel.cs, CommitAsync(), AddStubChange(), ApplyPendingTranslationKeys(), ClearChanges(), PackageRepository(), MainViewModel(), OpenSettings() (+6 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, MineralScanResultRepository(), GetAll(), if(), InsertOrThrow(), Get(), Factory() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, if(), Get(), HasMembers(), GetAllChannelNamesByCharacter(), GetAllByCharacter(), Perpetuum.Services.Channels (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetStandingsList(), AddMany(), GetStandingLogs(), CreateStandingsHolder(), GetReputationFor(), ToDictionary(), ReloadStandingForCharacter() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), Position(), IntersectsWith(), Point(), Perpetuum, GetRandomPosition(), GetPositions() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), OnInsertToDb(), ToDictionary(), SetTargetFromConfig(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, if() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Perpetuum.EntityFramework, GetName(), LoadByOwner(), LoadRawTree(), LoadTree(), Insert(), Update() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsCategoryExists(), Perpetuum, return(), while(), IsUniqueCategoryFlags(), IsCategory() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetByAlliance(), GetAllianceEidByCorporationEid(), GetAllianceName(), Perpetuum.Groups.Corporations, LoadCorporationInfo(), LoadAllianceRaces(), IsAllianceDefault() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, while(), Perpetuum.RequestHandlers.Zone.Containers, InRange(), CheckActiveModules(), HandleRequest(), CheckPvpState() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, Perpetuum.Modules.RemoteControl, OnStateChanged(), OnAction(), ItemPropertyModifier(), OnApplyingEffect(), foreach() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, ZoneSetTilesControl(), SendMessageToAll(), LockOrUnlockZoneLayers(), SwitchZoneDegrade(), using(), if(), HandleLocalRequest() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, SubmitItem(), UpdateOrDeleteItem(), while(), UpdateProgess(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, GenerateSpecimenProcessingItemList() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, using(), SteamManager(), switch(), TryInitUpnp(), TerrainFactory(), Start(), Perpetuum.Bootstrapper (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), TotalDistance2D(), Position(), DirectionTo(), Equals(), IsWithinRangeOf2D(), GetUlongHashCode() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, IsMissionCurrentlyRunning(), AnyMissionOfCategotryAndLevelRunning(), AnyMissionOfCategotryRunning(), GetMissionsInProgress(), AnyMissionFromTheListRunning(), Perpetuum.Services.MissionEngine.AdministratorObjects (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), Perpetuum.Zones, ToWorldPosition(), UpdateCorporation(), IsValidPosition(), IsTerrainConditionsMatchInRange(), DoAoeDamageAsync() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, CallingForHelp(), AddBodyPullThreat(), AddThreat(), SmartCreature(), UpdatePseudoThreats(), RecalculateOptimalCombatRange(), RemovePseudoThreat() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), GetPosition(), GetRelicInfo(), Init(), SetAlive(), SetLoots() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), if(), Perpetuum.Services.MissionEngine, switch(), Start(), DoBeams() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, AddOverheatEffect(), ProcessOverheat(), RemoveAllOverheatEffects(), switch(), ItemPropertyModifier(), Increase() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), ReloadAsync(), PresencesViewModel(), TryAddNew(), SaveAll() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Receive(), Open.Nat.Discovery, if(), RaiseDeviceFound(), foreach(), CloseUdpClients() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), OnAction(), MiningProbeAccuracy(), Perpetuum.Zones.Scanning.Modules, if(), ConsumeAmmo() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorDelete(), SpreadDecorChanges(), UpdateDecorSql(), SampleDecorEnvironment(), InsertDecorSql(), foreach(), DrawDecorEnvironment() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickAttributeMain_Click(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, NewItemDialog(), PickCategoryMain_Click() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), Send(), switch(), StartSending(), CreatePacket(), OnProcessOutputRawData(), IsConnected() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, LoadAsync(), AddItem(), BuildEnglishNameMap(), DeletePackage(), RemoveItem(), OnFilterTextChanged(), PackagesViewModel() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Update(), using(), MineralNodeRepository(), NullMineralNodeRepository, Insert() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): Area.cs, Slice(), SqrDistance(), Union(), Intersect(), FromRadius(), Distance(), Equals() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, switch(), using(), Start(), foreach(), Contains(), Perpetuum.Services.Sessions, OnConnectionAccepted() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, switch(), GetAllianceEidByFractionString(), foreach(), AllianceRoleHistory(), AllianceNameOrNickTaken(), return() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): SeasonAdminCommandHandlers.cs, SeasonStatus(), SeasonCreate(), SeasonDeactivate(), SeasonInfo(), SeasonForceEnd(), SeasonAddTier(), var() (+5 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Stop(), ProcessLayerActions(), Perpetuum.Zones.Terrains.Materials.Minerals, RunAction(), Start(), lock() (+5 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), SearchForAvailableComponents(), ToDictionary(), ToString(), SpawnRequiredComponentsAdmin(), ProcessComponentRequirement(), GetPrototypeDefinition() (+5 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), Shutdown(), StartShutdown(), StateToDictionary(), SendToAll(), SendStateToAll() (+5 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, if(), ForceUpdateGrids(), foreach(), GetVisibleArea(), EnqueueNewUpdates(), TerrainUpdateNotifier() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnCompleted(), foreach(), Observable, if(), Create(), Unsubscribe() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), NpcSpawnEventHandler(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), CleanupAllAttackers(), FindSpawnPosition(), GetHomePos() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), Perpetuum.Zones.Teleporting.Strategies, GetCharacterWizardInfo(), foreach(), if(), HardcodedLookUp() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Perpetuum.Zones, if(), IsWalkable(), GetZ(), IsWalkableForNpc(), SaveLayers() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): SeasonRepository.cs, LoadObjectivesAsync(), LoadLeaderboardRewardsAsync(), LoadAvgPointsPerDayAsync(), LoadAllSeasonsAsync(), LoadObjectiveCompletionAsync(), LoadActiveLast7DaysAsync(), LoadTiersAsync() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, RenewMappings(), ReleaseSessionMappings(), ReleaseAll(), DiscoverAsync(), NatDiscoverer, foreach() (+5 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateAlignedDebugBeam(), builderAction(), SendBeamsToPlayer(), Perpetuum.Zones, CreateSingleBeamToPositions(), CreateBeams() (+5 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), Perpetuum.Services.Mail, WriteMailToTargets(), return(), OpenMail(), ListFolder() (+5 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, OnCloneSourceChanged(), SeedTranslations(), Perpetuum.AdminTool.ViewModels, SaveAsync(), LoadCloneAsync(), CanSave(), Cancel() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): SeasonRepository.cs, SeasonRepository(), if(), INSERT(), ObjectiveCompletionRow(), return(), public(), LeaderboardEntryRow() (+5 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, OffsetInDirection(), FloodFill(), GetNonDiagonalNeighbours(), IsInRange(), GetNearestPoint(), return(), ToVector2() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetRequiredExtensions(), GetPrerequiredExtensionsOf(), Perpetuum.Services.ExtensionService, Extension(), GetExtensionsByAggregateField(), GetExtensionName(), GetExtensionIDByName() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitLevelTerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), using(), Perpetuum.Zones.Terrains.Terraforming, Update() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Build(), Beam(), WithVisibility(), WithType(), WithTarget(), WithSource(), WithBulletTime() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToCharacter(), SendToOnlineCharacters(), SendToCharacters(), SendToAccount(), IMessageSender (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, if(), Perpetuum.Network, OnReceived(), Connect(), EnqueueCompletionSource(), SendAsync() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), HandleRequest(), if(), ChangeAmmo(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeamIfVisible(), SendPacket(), SendTerrainData(), Stop(), ResetLogoutTimer(), Perpetuum.Zones (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, OnApplyingEffect(), AcceptVisitor(), ApplyEffect(), if(), CanApplyEffect(), SetRenewRequired() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ValidateSelectedPoints(), TargetSelectionValidator(), ITargetSelectionValidator, CreateValidator() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), SendPacket(), Stop(), SendTerrainData(), ResetLogoutTimer(), EnqueueLayerUpdates() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, IsContributing(), CreateActiveEnergyState(), GetDebugInfo(), CreateWarmUpEnergyState(), GetLevelIncrease(), Perpetuum.Zones.PBS.ProductionNodes, OnUpdate() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, ToString(), IsRoamingPosition(), while(), for(), CompareTo(), Distance() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByEid(), Get(), Exists(), GetByCategoryFlags(), GetAll(), Perpetuum.EntityFramework (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), GetValue(), IsDBNull(), default(), Perpetuum.Data, ToInsertString(), RecordToDictionary() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, IMineralConfigurationReader, MineralConfiguration, foreach(), if(), IMineralConfiguration, return() (+4 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetProximityProbeEids(), Get(), GetMaximumProbeAmount(), GetOrThrow(), GetLandMineEids(), Perpetuum.Groups.Corporations (+4 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, Open.Nat, GetExternalIPAsync(), Touch(), ReleaseAll(), ReleaseSessionMappings(), UnregisterMapping(), GetSpecificMappingAsync() (+4 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsAnyConstructibleWithinRadius2D(), GetUnitsWithinRange2D(), GetUnits(), GetTeleportColumns(), UpdateUnitRelations(), IsOverlappingWithCategory(), Perpetuum.Zones (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper(), SetDockingBaseVisibleOnMap(), Perpetuum.Zones.PBS, SetNetworkVisibleOnTerritoryMap(), OnSave(), if() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, UnitStates(), ToString(), SetFlag(), Unit, Perpetuum.Units, HasFlag() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, NextWaveReady(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, foreach(), IsLocalRadiusClearForBase(), IsValidSpawnPosition(), SetSpawnDelay(), RunTask() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateUnitVisibility(), UpdateVisibility(), Perpetuum.Zones.RemoteControl, AcceptVisitor(), OnUnitLockStateChanged(), IsHostileFor(), IsDetected() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, ArgumentOutOfRangeException(), switch(), SendDrawFunctionFinished(), while(), DrawOneCategory(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithDamages(), WithAllDamageTypes(), Perpetuum.Modules.Weapons, CalculateDamages(), Build(), foreach(), Damage() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToDictionary(), return(), ToString(), InsertToDb(), DeleteFromDb(), Equals() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailBeginTutorial(), using(), SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail, NewMailCount(), ListMails(), ListUsedFolders() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToDictionary(), ToPropertyModifier(), UpdateIfRelated(), ToString(), AddToDictionary(), Perpetuum.Items, IsRelated() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RefineQuery(), return(), Refinery, Perpetuum.Services.ProductionEngine.Facilities, GetAdditiveComponent(), GetMaterialExtensionBonus() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Serialize(), ServerInfoManager(), ServerInfo, Perpetuum.Services.Relay, if(), GetServerInfo() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdateVisibility(), UpdatePlayerVisibility(), IsInRangeOf3D(), GetVisibility(), IsDetected(), GetUnitsWithinRange2D() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), switch(), ProductionInProgressRepository(), ToDictionary(), PauseProduction(), GetAll(), if() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, FromRecord(), if(), GetConfigMissionsByCategoryAndLevel(), foreach(), CollectMyMissions(), Perpetuum.Services.MissionEngine.Missions (+4 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Perpetuum.StateMachines, DirectClear(), if(), OnStateChanged(), Clear(), Update() (+4 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, NotImplementedException(), ToString(), HasActivePresence(), GetActivePresence() (+4 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionReward(), CheckStanding(), FromRecord(), MissionProgressUpdate, MissionIssuer(), ToDictionary() (+4 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, InfoBuilder(), Visit(), Perpetuum.RequestHandlers, GetEntityDefaults(), AddItemInfo(), AddEntityInfo() (+4 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, UnstackAmount, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckPvpState(), CheckCombatState(), CheckActiveModules(), CheckContainerType(), CheckFieldTerminalRange(), UnequipAmmo (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), return(), ReloadItems(), CorporateHangarFolder, if(), CreateCorporateHangarFolder() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, ChangeLeader(), GetGang(), CreateGang(), DisbandGang(), GetGangByMember(), Perpetuum.Groups.Gangs (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, if(), InitGame(), foreach(), InitContainer(), InitRelayManager(), ReleaseAllUpnp(), TypedParameter() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, QueueItem, RemovePlayer(), ProcessQueueAsync(), Update(), EnqueuePlayer(), foreach(), GetQueueInfoDictionary() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, foreach(), GetCells(), GetCellCoordIndex(), GetCell(), for(), Grid() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, GetMostValuableTarget(), AddOrUpdateIndustrialTargetWithValue(), foreach(), Contains(), Clear(), IndustrialValueManager (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): Presence.cs, OnFlockNpcCreated(), FlockFactory(), CreateFlock(), LoadFlocks(), ClearFlocks(), ToDictionary(), Update() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, if(), GetParentModule(), GetOrLoadParentEntity(), GetParentRobot(), Ammo, ModifyOptimalRange() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, IsMedicineLeft(), HealWallsInRadius(), GetWallHealerRadius(), Initialize(), GetWallHealerCycleTime(), Perpetuum.Zones.PlantTools, OnUpdate() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, AcceptVisitor(), Update(), Use(), Perpetuum.Services.MissionEngine.MissionStructures, IsInAlarmSwitchRange(), CreateInteractionBeam(), catch() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, if(), Perpetuum.Items.Templates, GetStarterMaster(), GetRelatedTemplateOrDefault(), GetRelatedTemplate(), FilterByRaceID() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, Perpetuum.Containers, PerpetuumException(), PublicCorporationHangarStorage(), ToDictionary(), if(), AcceptVisitor() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, IN(), GetExclusionCategories(), GetDestinations(), ICustomRiftConfigReader, GetPosition(), ToString(), TrySpawnRift() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, OnSaveClick(), OnReloadClick(), OnRemoveClick(), OnAddClick(), InitializeComponent(), if() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetMaxRegisteredCount(), SendDeviceDead(), SendDeviceCreated(), SetDespawnTime(), ReloadRegistration(), OnDeviceDead(), GetRegisteredCharacters() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnEnterZone(), Initialize(), GetConstructionRadius(), OnDead(), CheckDefinitionRelatedConditionsOrThrow(), Perpetuum.Zones.PBS, OnSummonSuccess() (+4 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, OnTargetScanned(), ContainerScannerModule, foreach(), if(), ContainerScanner(), Visit() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Enter(), FillModuleActivators(), ComputeRetreatDistance(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDestination(), ToAggressorAI(), WriteLog() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), Generate(), GetGenerators(), LootGenerator(), GetInfos(), SplittableLootGenerator() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, ArgumentOutOfRangeException(), WriteReportByType(), GetColorBySpotType(), if(), foreach(), switch() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, RemoveEffects(), while(), Update(), Remove(), if(), EffectHandler(), foreach() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Init(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, switch(), ToDictionary(), ToString(), DeleteFromDb() (+3 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, if(), AddComponent(), foreach(), HasDuplicateIngredients(), UpdateCategory(), LoadFromClone() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, for(), FindRelicPosition(), Perpetuum.Services.Relics, GetNextRelicType(), if(), OutpostRelicManager() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), CreateAndAddFlock(), AddFlock(), OnFlockAdded(), if(), Log(), foreach() (+3 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemScoreSum(), CreateFromDictionary(), BuildComponents(), Perpetuum.Items.Templates, ModulesFromDictionary(), ItemsFromDictionary(), OnValidate() (+3 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), Perpetuum.Services.Relics, GetTimeSpan(), GetZoneConfig(), GetZoneRelicConfiguration(), GetMax() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, CharacterExtensionCollection(), foreach(), GetAll(), GetEnumerator(), if(), SelectById() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetZoneConfig(), GetForZone(), GetMaxLevel(), GetMaxRifts(), CreateZoneRiftConfigFromRecord(), ZoneRiftConfig() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, catch(), CombatLogger(), Expired(), Factory(), Log(), Update() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildInsertEntityWithStats(), AddIfChanged(), ComputeDeleteChanges(), foreach(), if(), BuildStatChanges() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnSaveClick(), if(), OnReloadClick(), FlocksView(), OnRemoveClick(), OnAddClick() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, AddToDictionary(), Add(), ToDictionary(), Multiply(), NormalizeExtensionBonus(), Perpetuum.Items, ArgumentOutOfRangeException() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), RemoveProcess(), Stop(), Perpetuum.Threading.Process, if(), AddProcess() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnDiscardClick(), EntityDetailView(), FindParentEntitiesVm(), OnAddStatClick(), InitializeComponent(), OnDeleteEntityClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnCancelClick(), InitializeComponent(), if(), OnTestClick(), Perpetuum.AdminTool.Views, OnSaveClick() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ToString(), if(), HandleMissionEvent(), ToDictionary(), ProgressCounter(), OnHandleMissionEvent(), foreach() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, return(), GetStorage(), if(), InitConnected(), OnRemoveFromGame(), GetPricePerSecond(), GetDockingBase() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), Update(), foreach(), Start(), Stop(), CompositeProcess() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): Module.cs, ParentIsPlayer(), AcceptVisitor(), GetPropertyModifier(), GetPropertyModifiers(), BuildModuleInfoPacket(), ToDictionary(), Unequip() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Insert(), GetAll(), Delete(), GetBySteamId(), GetAccessLevel(), Update(), PerpetuumException() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildDeletePackageItem(), BuildDeletePackage(), Perpetuum.AdminTool.Packages, BuildInsertPackageWithItems(), BuildUpdatePackage(), foreach() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, foreach(), CalculateHashCode(), Update(), InsertAndGetIdentity(), Insert(), ToDictionary() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, foreach(), Contains(), if(), GetOrAddHostile(), ToDebugString() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, GetHarvestedAmountPerCycle(), Factory(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PlantHarvester(), return(), PerpetuumException() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IsMember(), HasMembers(), IChannelMemberRepository, Insert(), GetAllByCharacter(), Update() (+3 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Deploy(), catch(), CountNonDiagonalPlants(), using(), Perpetuum.Zones.PlantTools, PerpetuumException(), return() (+3 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, Delete(), IStandingRepository, InsertStandingLog(), GetAll(), GetStandingLogs() (+3 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), Perpetuum.Zones.Intrusion, GetMySitesLog(), DoSiegeCorporationSharePayOutAsync(), DoSiegeCorporationSharePayOut(), foreach() (+3 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, MemberJoin(), IChannelLogger, if(), Log(), ChannelLoggerFactory(), TopicChanged() (+3 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnEnterZone(), GetSourceList(), if(), GetTeleportDescriptions(), AcceptVisitor(), ToDictionary() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, HandleOffensivePVPCheck(), GetLineOfSight(), SendModuleStateToPlayer(), IsInRange(), ModifyValueByOptimalRange(), if(), SendModuleErrorToPlayer() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, GetLiveHighwaySegments(), BoundingArea(), Factory(), using(), Perpetuum.Zones.PBS, Update(), SubmitMore() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, return(), PrivateCorporation(), LogTransaction(), CanPayOut(), if(), GetMemberRole(), CanTransfer() (+3 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, GetNeighbours(), ComputeDistrict(), Area(), GetHashCode(), FromXY(), ToArea(), while() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasAllRoles(), GetHighestContainerAccess(), ClearRole(), GetRelatedRemoveAccess(), CleanUpHangarAccess(), SetRole(), IsAnyRole() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, if(), AddProperty(), AcceptVisitor(), ConsumePlasma(), Perpetuum.Modules, OnError() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, CompositeProcess(), if(), TimedProcess(), AsyncProcess(), Perpetuum.Threading.Process, ToCompositeProcess() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): RobotTemplatesViewModel.cs, RobotTemplatesViewModel(), Save(), ValidateGenxy(), TryAddNew(), RemoveRow(), MatchesFilter(), ReloadAsync() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, while(), ServerStart(), StartServer(), StopServer(), PerpetuumServerService2(), Perpetuum.ServerService2 (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, return(), Equals(), if(), GetHashCode(), Perpetuum.EntityFramework, ToString() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, if(), ToAggressorAI() (+3 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), foreach(), OnRemove(), if(), ExtendTimerOnce(), AppendTopScoresToPacket(), SendSAPPlayerInfoPacketToPlayer() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, if(), Perpetuum.Units, OptionalPropertyChangeEventHandler(), OptionalPropertyCollection, OnPropertyChanged(), GetEnumerator() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, PostCoreSubtract(), ToDictionary(), TryCollectCoreConsumption(), CreateActiveEnergyState(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), OnEnterZone() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToDictionary(), SampleEnvironment(), Position(), Tile, Perpetuum.Zones.Environments, FromDictionary(), CollectEnvironmentData() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Perpetuum.Zones.Beams, Clear(), foreach(), if(), OnSubscribe(), Subscribe() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), LogEventBase(), Perpetuum.Services.TechTree, Perpetuum.Log (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): Egg.cs, AddSummoner(), if(), Exit(), BeginSummonState(), Enter(), foreach(), Update() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, IsValidClient(), CreateUdpClients(), for(), BuildUpnpNatDeviceInfo(), UpnpNatDeviceInfo(), ReadXmlResponse(), lock() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, foreach(), ConvertIntArray(), converter(), ConvertLong(), ConvertFloat(), ConvertInt(), switch() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, catch(), Open.Nat.Pmp, foreach(), if(), IsSearchAddress(), Discover() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TryInvokeStrategy(), TargetPropagatedPrimary(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetClosest(), TargetMostHatedOrClosest() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, ApplyBlobPenalty(), BlobEffectProperty(), BlobHandler(), if(), UpdateBlob(), UpdateBlobLevel() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, return(), Perpetuum, ToString(), ToDictionary(), if(), Equals() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingLogs(), GetReputationFor(), WriteStandingLog(), TryGetStanding(), Perpetuum.Services.Standing, IStandingHandler (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition(), GetHashCode(), foreach(), TryGetMinSlope(), ToString() (+3 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Get(), Delete(), DeleteMember(), Update(), UpdateMemberRole(), Insert(), Perpetuum.Groups.Gangs (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, IsHostilePlayer(), OnBeforeRemovedFromZone(), OnUpdate(), Perpetuum.Zones.RemoteControl, RemoteChannelDeactivated(), RemoveFromZone(), Scoop() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): MarketAutoOrdersManager.cs, MarketAutoOrdersManager.cs, Update(), Stop(), Start(), using(), Perpetuum.Services.MarketEngine, ConsolidateStatistics() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetLockForHostile(), CombatAI(), BuildPath(), ProcessHostiles(), if(), UpdatePrimaryTarget(), while() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), CreateNew(), OnPropertyChanged(), Perpetuum.AdminTool.Templates, OnIsQueuedChanged(), ApplySnapshot() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, ToDictionary(), RelayInfoBuilder(), ConfigOnlyAllowAdmins(), Factory(), if(), RelayInfo (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, GetRunningMissionsSql(), foreach(), CreateFromRecord(), CreateFromProgressUpdate(), Perpetuum.Services.MissionEngine.Missions, LoadZoneTargets(), ToString() (+2 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantRule(), for(), GetPlantInfoForClient(), foreach(), if(), Perpetuum.Zones.Terrains.Materials.Plants (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildReinforcePacket(), GetRandomModifier(), BuildIntrusionPacket(), CalculateTime(), foreach(), Visit() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), BeamBuilder(), BeamExpiredCallback(), Dispose(), if(), Beam() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonLeaderboardReward, Season, SeasonCharacterPoints, SeasonActivityRate, Perpetuum.Services.Seasons (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Initialize(), LoadFromClone(), Perpetuum.AdminTool.NewRobot, RemoveRow(), HasDuplicates(), ExtensionPickItem() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), Perpetuum.RequestHandlers.Markets, if(), MarketModifyOrder(), HandleRequest(), catch() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, AddUnit(), Enter(), GetPlayer(), IZone, GetUnit() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, catch(), Perpetuum.RequestHandlers.Trades, using(), lock(), if(), TradeAccept() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Perpetuum.AdminTool.NewItem, LoadFromClone(), RemoveConfigRow(), Initialize(), AddConfigRow(), if() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Perpetuum.Services.TechTree, GetHashCode(), GetEnablerExtension(), CreateFromDataRecord(), Extension(), while(), Traverse() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnError(), foreach(), GetDamageBuilder(), OnAction(), ModifyValueByReactorRadiation(), AddProperty() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), CleanUp(), foreach(), if(), MarketCleanUpService(), Perpetuum.Services.MarketEngine (+2 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, IsItemResearchable(), GetResultingDefinitionFromCalibrationDefinition(), GetProductionPriceModifier(), GetOriginalDefinitionFromPrototype(), GetProductionDuration() (+2 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, ForceDeconstruct(), SendAttackAlert(), SendNodeUpdate(), SetToDeconstruct(), SetOnlineStatus(), OnOrphanedStateChanged(), OnOnlineStatusChanged() (+2 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), Update(), GetAll(), Insert(), Perpetuum, IRepository (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), foreach(), if(), Entity(), OnEnlistTransaction(), OnCompletedTransaction(), OnSaveToDb() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnCommitClick(), OnOpenSettingsClick(), MainWindow(), Perpetuum.AdminTool.Views, OnLogoutClick(), InitializeComponent() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, Query(), CreateTransactionAsync(), CreateTransaction(), action(), DbQueryFactory(), Perpetuum.Data (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, foreach(), catch(), OnUpdate(), using(), Perpetuum.Zones.RemoteControl, SetTurretType(), Save() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), InitProperties(), Perpetuum.Robots, GetPropertyModifier(), CheckPowerGridForModule(), CheckCpuForModule(), BuildPropertiesDictionary() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch(), GenerateFakeInfoForArtifact(), MissionTargetSuccessInfoGenerator(), if(), GenerateFakeInfoByChoosenPosition() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), Perpetuum.Threading, Read(), TimeoutException(), if(), ReadLock() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), Insert(), Update(), Perpetuum.Services.Sparks.Teleports, Delete(), Get(), GetAll() (+2 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendByte(), AppendLong(), AppendByteArray(), AppendInt(), BinaryStream(), AppendGuid(), ReadBytes() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): Flock.cs, LootGenerator(), OnNpcCreated(), if(), RemoveMember(), Log(), OnAllMembersDead(), CreateMemberInZone() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveModPropertyRow(), RemoveAggModRow(), foreach(), Initialize(), LoadFromClone() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, Perpetuum.RequestHandlers, foreach(), if(), LoadAll() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), GetDecalibratedEfficiencies(), CreateFromRecord(), LoadByProductionId(), IsActive(), if(), SetRounds() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, if(), Perpetuum.Accounting.Characters, SubtractFromWallet(), walletFactory(), TransferCredit(), GetWallet() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), Update(), GetAll(), foreach(), Perpetuum.Zones.ZoneEntityRepositories, if() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ToDictionary(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction(), SetOnlineStatus(), OnUpdateToDb(), OnLoadFromDb(), ExtractWithinRange() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Crypt(), Decrypt(), Perpetuum, for(), Rc4() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, WeatherEventListener(), ZonesModule, WeatherService(), StrongholdPlayerStateManager(), foreach() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, AccountWallet(), SetBalance(), OnCommited(), OnBalanceUpdating(), PerpetuumException(), if() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): Layer.cs, Perpetuum.Zones.Terrains, SetValue(), SetArea(), if(), GetArea(), CopyFromStreamToArea(), fixed() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, Perpetuum.Zones, GetAll(), GetStorage(), foreach(), IZoneConfigurationReader, ZoneConfigurationReader() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, using(), Encrypt(), GetCharacterFromEncryptedTicket(), if(), TryDecrypt(), Perpetuum.Zones (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, foreach(), Flush(), Perpetuum.Log.Loggers, if(), while(), FileLogger() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), GetFormula(), if(), IsPublic(), Perpetuum, GetDefaultValue() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, return(), if(), for(), Profiler, ExecutionTimeOf(), Perpetuum (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), GetSpecificMappingAsync(), RegisterMapping(), Open.Nat.Pmp, PmpNatDevice(), ToString(), catch() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, LoadAllAsync(), ToInt(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository(), if(), ToLong() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), Perpetuum.Services.EventServices, Log(), Stop(), OnMessageReceived(), Update(), Start() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), using(), PackItems, Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): SeasonObjectiveRow.cs, SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), if(), OnPropertyChanged(), OnSelectedPackageChanged(), InitializeMaterialLists(), OnActivityTypeChanged() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetSuccessfullyFinishedMissions(), ResetFinishedMissionsOnServer(), if(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, FinishedMissionsClearCache(), AddToFinishedMissions() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, CheckNonConcreteAndThrow(), if(), IsPositionValidForPlantingOrThrow(), for(), IsWallAmountMatch(), PutPlantOrThrow(), PlantSeedDeployer() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, switch(), SocialConfirmPendingFriendRequest, PerpetuumException() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), QuadTreeNode(), TryAdd(), if(), GetItems(), GetNodes() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), Perpetuum.Services.MarketEngine, SparkActivator(), Ice(), Activate(), ExtensionPointActivator() (+2 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, DeleteByID(), Get(), Delete(), Insert() (+2 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.20
Nodes (10): Item.cs, AddPropertiesToDictionary(), UpdateAllProperties(), StackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), if(), GetBasePropertyModifier() (+2 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, ShieldGeneratorModule(), SetupEffect(), switch(), UpdateProperty(), AddProperty(), AcceptVisitor() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetInsuranceDays(), catch(), GetFacilityInfo(), GetFeeExtensionBonus(), GetSlotExtensionBonus(), GetTimeExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, GetVolunteer(), GetExpiredVolunteers(), ClearVolunteer(), AddVolunteer(), Perpetuum.Groups.Corporations, TakeOverCeoRole() (+2 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, GetNeighbours(), for(), foreach(), Vector2(), if(), Point(), SqrDistance() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), CreateTeleportDescriptionFromRecord(), GetAll(), if(), in(), UpdateActive() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, IsHostileFor(), foreach(), AcceptVisitor(), AreaBomb, Initialize(), if() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CharacterFittingPresetRepository(), CorporationFittingPresetRepository(), GetFittingPresetRepository(), Perpetuum.RequestHandlers.FittingPreset, Sender(), SendAllPresetsToCharacter() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, CleanEnvironmentByUnit(), BlockingInfo(), CleanBlockingByDefinition(), ZoneExtensions, Perpetuum.Zones, DrawBlockingByDefinition(), DrawEnvironmentByUnit() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Set(), if(), AttributeFlagsCatalog(), Bit(), foreach() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnError(), CanApplyEffect(), AddProperty(), if(), OnApplyingEffect(), RemoteSensorBoosterModule() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, SetDeconstructionRight(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases, OnEnterZone(), Kill(), foreach(), JoinChannel() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, if(), ActiveCoreState(), Enter(), EnergyStateFactory(), PBSTurret(), IsHostileCorporation(), OnUpdate() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), if(), OnTick(), Perpetuum.Zones.Effects, OnRemoved(), SetCorporationEid() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Stop(), Start(), StopAndDispose(), ProcessQueue(), Create(), EnqueueMove(), foreach() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector, GetBonusWithConditions(), foreach(), ToDictionary(), RemoveBonus() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, GetNextWave(), CheckReinforcements(), CheckState(), FindSpawnPosition(), GetActiveReinforcments(), ExpireWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, TerraformHandler(), foreach(), SendAffectedPositions(), ProcessAffectedPositions(), EnqueueTerraformingOperation(), if(), while() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnFlockAdded(), foreach(), OnUpdate(), ToString(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, RemoveFlock(), ResetDynamicDespawnTimer() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent(), OnPropertyChanged(), ApplySnapshot(), OnIsQueuedChanged(), EntityDefaultRow() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnHandleSocketException(), catch(), if(), Disconnect(), Receive(), while(), TcpConnection() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, using(), HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), HandleRequest(), for(), foreach(), if(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, UnusedLanguages(), Perpetuum.AdminTool.Translations, Save(), TryAddLanguage(), TryAddKey(), RemoveRow(), Load() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), GetAmmo(), UnequipAmmoToContainer(), Perpetuum.Modules, InitAmmo(), ConsumeAmmo(), CheckLoadableAmmo() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, UnpackItems, using(), HandleRequest(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifactsByMissionGuid(), InsertArtifact(), GetArtifactInfo(), GetArtifactLoots(), GetArtifacts() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views, OnNewEntityClick(), InitializeComponent(), OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, UpdateRelics(), using(), while(), RefreshBeam(), DoGetRelicListDictionary(), AddRelicToZone(), if() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, Perpetuum.Robots, LoadRobotOrThrow(), RobotHelper(), IsSelected(), GetOrLoadRobotForCharacter(), if() (+2 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, if(), GetLocalPublicContainer(), DeleteFromDb(), ReturnToLocalPublicContainer(), WriteLog(), TransportAssignment(), PaybackReward() (+2 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): DbQuery.cs, SetParameters(), ExecuteNonQuery(), ExecuteSingleRow(), return(), Perpetuum.Data, DbConnectionFactory(), CommandText() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), LoadIssuer(), foreach(), CheckConsistency(), CoinQuantity(), AcceptVisitor(), IsExistingIndex() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), if(), Get(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), SaveToDb() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ToHomeAI(), Update(), if(), Enter() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), UpdateUnitVisibility(), UpdatePlayerVisibility(), SelectOptimalLockTargetFor(), Perpetuum.Zones.NpcSystem, OnUnitLockStateChanged(), OnUnitEffectChanged() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, NpcReinforcementWave(), SetActivePresence(), IsActivePresence(), ReferenceEquals(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ReferenceEquals(), SapAttackerPresence(), ToString(), SetActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, DeactivatePresence() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), ComputeBulkChanges(), if(), BuildDelete(), foreach() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), using(), CreateItem(), CreateItemRequestHandler() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, if(), Perpetuum.Containers, GetOrThrow(), AcceptVisitor(), CreateWithRandomEID() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), NotImplementedException(), Perpetuum.Services.EventServices.EventProcessors, OnError(), IEventProcessor, OnNext() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, CheckExtensionLevelAndThrowIfFailed(), HandleRequest(), SparkTeleportUse(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), if() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), AddStat(), Discard(), EnqueueDelete(), EntityDetailViewModel(), Save(), RemoveSelectedStat() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), SetFriendSocialState(), ICharacterSocial, RemoveFriend(), GetFriends(), Perpetuum.Services.Social (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, OnRemoved(), OnTick(), ToString(), Perpetuum.Zones.Effects (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): Gate.cs, UseGateWithCharacter(), using(), OpenOrClose(), HasAccess(), Gate(), for(), DeleteAndCleanUp() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, NotImplementedException(), CachedCharacterProfileRepository(), Get(), GetAll(), GetAllByAccount(), Remove() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), Perpetuum.Zones.Scanning.Results, Create(), if(), MineralScanResultItem(), ToDictionary() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, switch(), Load(), ArgumentOutOfRangeException(), if(), foreach() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, Equals(), ClearAllConcrete(), SetFlags(), TerrainControlInfo, return(), Perpetuum.Zones.Terrains (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, AddMember(), foreach(), ReprocessSession(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine, GetQueryDictionary() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, Open.Nat.Utils, UnicastAddresses(), ipExtractor(), GatewayAddresses(), DnsAddresses(), IPAddressesProvider (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), IsSkipped(), Perpetuum.Services.ProductionEngine, ProductionComponent(), EffectiveAmount(), switch() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveRow(), HasDuplicateFields(), AddRow(), foreach(), LoadFromClone() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, ComputeBulkChanges(), BuildInsert(), BuildDelete(), Perpetuum.AdminTool.Editing, RawSqlChange(), foreach() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): Lock.cs, Update(), switch(), Start(), LockEventHandler(), Lock(), Cancel(), AcceptVisitor() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), GetLogEventRecords(), GetAll(), Perpetuum.Services.TechTree, CreateLogEventFromRecord(), if() (+1 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, CalculateValue(), Update(), OnAfterPropertyChanging(), OnPropertyChanged(), OnPropertyChanging(), NullProperty(), SetValue() (+1 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), Perpetuum.Services.MissionEngine, IsRandomMissionAvailable(), IsCollectorAvailable(), CheckTutorialMissions(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Stop(), AsyncProcess(), catch(), if(), Perpetuum.Threading.Process, while() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), OnLoaded(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnReloadClick() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), SetDespawnTime(), OnEnterZone(), GetTargetUnits(), foreach(), ApplyEffect() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, GetAll(), ChannelRepository(), Channel(), Delete(), Update(), Insert() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingsHolder(), StandingHandler(), if(), SetStanding(), SendStandingDataChangedToHosts(), GetOrAddStandingHolder(), OnStandingUpdated() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, IsEmpty(), ToString(), ToDictionary(), string(), Perpetuum.GenXY, FromObject(), FromDictionary() (+1 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, foreach(), DeleteRegisteredMembers(), ClearMembersFromSql() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, if(), catch(), foreach(), HandleRequest(), using() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetCommand(), if(), MessageBuilder(), ToCharacters(), ToCorporation(), WithError(), SetupMessageSender() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), Perpetuum.Modules, OnError(), AcceptVisitor(), OnAction(), if() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, if(), CalculateBufferOffset(), HandleRequest(), foreach(), ZoneSmooth, return() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthenticateAsync(), if(), catch(), AuthOutcome, Perpetuum.AdminTool.Data, ToSha1() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, if(), IsMatchingWithItem(), ResearchKit(), GetResearchLevel(), GetCalibrationDefaults() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, foreach(), CreateFromDbDataRecord(), RareMaterialHandler(), RareMaterialInfo(), GenerateRareMaterials(), Perpetuum.Zones.Terrains.Materials (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, if(), SelectOpposingAlliance(), IsCorporationDefault(), LoadAllianceInfo(), GetAllianceEidByRace(), GetAllianceEidByPostFix(), GetAllDefaultCorporationEid() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, IRelicLoot, foreach(), HasValidLoots(), GenerateLoot(), GetRelicLoots(), CreateRelicLootFromRecord(), RelicLootReader (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, GenerateNewNode(), AddNode(), foreach(), RunAction(), TryGetNode(), WriteLog(), if() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, switch(), ToDictionary(), if(), CombatSummary(), Factory(), HandleCombatEvent() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), Bitmap(), CreatePassableBitmap(), Perpetuum.Zones, if(), SaveBitmap() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), GetApplicationsByCharacter(), GetApplications(), foreach() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), SimulateFitting(), PowerGridProperty(), if(), DecayChanceProperty(), CpuProperty(), CalculateValue() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateSuccessBeam(), CreateInteractionBeam(), IsBeamPublic(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, if() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, EnsureLock(), BuildPath(), RunSupportModules(), while(), UpdateMovement(), SupportAI(), if() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Update(), Perpetuum.Timers, Reset(), IsPassed(), if(), action() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), OnIsInDetailChanged(), foreach(), Perpetuum.AdminTool.ViewModels, OnShowPackagesChanged(), if(), ShowSeasons() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetRobotComponentExtensionBonus(), GetAllSchoolExtensions(), GetAllCorporationExtensions(), GetExtensions(), GetAllMajorExtensions(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, foreach(), EffectHelper(), GetEffectInfosDictionary(), GetEffectInfo(), GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), switch(), LoadIssuer(), if(), ArgumentOutOfRangeException(), GetSlimInfo(), GenerateMissionFromRecord() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, return(), LoggerCache(), LoggersModule, Perpetuum.Bootstrapper.Modules, if(), Load() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetTransactionType(), SetCharacter(), SetCreditBalance(), SetCreditChange(), Perpetuum.Common.Loggers.Transaction, SetInvolvedCharacter(), Build() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, foreach(), MarketAddCategory(), Perpetuum.RequestHandlers.Markets, using(), switch(), if() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, Use(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CreateSuccessBeam(), CanUseAndCheckError() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), ToDictionary(), ToGenxyString(), Perpetuum.Robots.Fitting, if() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, CreateGarden(), action(), ClearConcreteCircle(), foreach() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), OnActivityTypeChanged(), if(), OnPropertyChanged(), GetEffectiveRateLabel(), OnPointsPerUnitChanged() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, while(), if(), CoveringAI(), UpdateMovement(), PruneInactiveHostiles(), foreach(), BuildPath() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IsBanned(), Perpetuum.Services.Channels, UnBanAll(), GetBannedCharacters(), UnBan(), IChannelBanRepository (+1 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Update(), Start(), ForceSpawnRelicAt(), Perpetuum.Services.Relics, IRelicManager, GetRelicListDictionary() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, EnqueuePlayer(), SendReplyCommand(), IZoneEnterQueueService, LoadPlayerAndSendReply(), RemovePlayer(), GetQueueInfoDictionary() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBanAll(), UnBan(), Ban(), GetBannedCharacters(), ChannelBanRepository, Perpetuum.Services.Channels (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), RefreshAllAsync(), Perpetuum.AdminTool.Common, foreach(), LookupCache, while() (+1 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), IGangRepository, GetGangIDByMember(), Perpetuum.Groups.Gangs, DeleteMember(), InsertMember() (+1 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), BuildInsert(), BuildDelete() (+1 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, GetProperties(), CreateEffect(), EccmModule(), Perpetuum.Modules.EffectModules, OnAction(), if() (+1 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, SetDespawnTime(), OnUpdate(), CheckDeploymentAndThrow(), OnEnterZone(), GetTargetUnits(), foreach(), ApplyEffect() (+1 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, ItemShopEntry(), CreateItemShopEntryFromRecord(), GetEntry(), IsInOperationRange(), EntriesToDictionary(), foreach(), Perpetuum.Services.ItemShop (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, GetDebugInfo(), AcceptVisitor(), PBSActiveObjectAction(), ToDictionary(), PBSCoreTransmitter(), Perpetuum.Zones.PBS.CoreTransmitters (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, Perpetuum.AdminTool.Seasons, CreateNew(), if(), SeasonRow(), ApplySnapshot() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, using(), CreateTeleportStrategy(), HandleRequest(), Perpetuum.RequestHandlers.Zone, GetTeleportDescription(), GetTeleport(), VisitMobileWorldTeleport() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), Start(), Stop(), RefreshQueue(), Perpetuum.Services.Relay, foreach(), EnqueueAccount() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow(), OnCancelClick(), InitializeComponent(), OnDoubleClick(), OnOkClick(), Perpetuum.AdminTool.Views (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), if(), GetHistory(), Perpetuum.Players, NpcDeathLogEvent, WriteLogEventToDb() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, ProcessAreaHelper(), AcceptVisitor(), Prepare(), DoTerraform(), FillBufferWithCurrentAltitude(), if(), return() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, SpawnNpcs(), foreach(), CreateLoots(), if(), Perpetuum.Zones.Artifacts.Scanners, Scan() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, GetDamageBuilder(), CheckAccuracy(), Perpetuum.Modules.Weapons, switch(), UpdateProperty(), ApplyEffectModifiers(), AcceptVisitor() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), Vector2(), DistanceFromLineSegment(), DirectionTo(), DirectionToVector(), DistanceFalloff() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnBalanceUpdating(), GetBalance(), CharacterWallet(), switch(), Perpetuum.Accounting.Characters, SetBalance() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), ComputeBulkChanges(), foreach() (+1 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, HandleMessage(), DirectMessenger(), if(), ChatEcho(), NpcChatEcho() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, PerpetuumException(), Create(), Perpetuum, foreach(), if(), SetData() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), catch(), AdministerDelivery(), foreach(), SendCommandWithTransportAssignmentsAndContainer(), TransportAssignment(), using() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), OnUpdate(), IsInRangeOf3D(), GetNoticedUnits(), OnUnitsFound(), AcceptVisitor(), LandMine (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, ContainerFinder(), ContainerMover, Perpetuum.RequestHandlers, if(), using(), foreach() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Perpetuum.Zones.Effects, ToString(), NewToken(), Equals(), if(), GetHashCode() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, using(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSMakeConnection, foreach(), HandleRequest() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, CheckExtensions(), Check(), if(), Perpetuum.Items, ItemEnablerExtensionChecker(), Visit() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Build(), AppendEntityInsert(), if(), RawSqlChange(), Perpetuum.AdminTool.NewItem, foreach() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, NotSupportedException(), while(), MappingException(), InternalCreatePortMapAsync(), if(), DeletePortMapAsync(), CreatePortMapListen() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), Perpetuum.Zones.Artifacts, DynamicArtifactInfo(), NonPersistentArtifactInfo(), if(), GenerateArtifactInfo() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): SeasonDetailViewModel.cs, ScoringModeOption(), OnPropertyChanged(), ActivityTypeOption(), ObjectiveFilterOption(), if(), foreach(), IsCategoryMatch() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Perpetuum.Zones.Scanning.Scanners, using(), if(), Visit(), BuildScanOneTileResultPacket(), OnMineralScanned() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, RandomizeDirection(), Visit(), foreach(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, if() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CombatLogSaver(), CreateReportData(), Perpetuum.Zones.CombatLogs, if(), SaveParticipantsToDb(), Save() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, if(), Enter(), ActiveEnergyState(), EnergyStateFactory(), foreach(), WarmUpEnergyState(), RefreshAll() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, AddStandingInfoToDictonary(), if(), IHaveStandingLimit, IStandingController (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, CreateFromRecord(), RedeemDone(), if(), foreach(), RedeemableItemInfo(), GoodiePackHandler(), Redeem() (+1 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, GetTrade(), AddTrade(), ClearTrade(), Perpetuum.Services.Trading, TradeService, if() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Contains(), Clear(), Remove(), Set(), Perpetuum.EntityFramework, ToGenxyString(), return() (+1 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), MembersCount(), GetFlock(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers(), GetFlockOrThrow() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneRemoteRepairAmount(), Initialize(), ModifyDroneMiningAmount(), ModifyDroneDamage(), ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), Perpetuum.Items.Ammos (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, GetTimeRemained(), Stop(), Update(), SetEvent(), Perpetuum.Services.EventServices, Start(), GetBonus() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSReprocessEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSMillEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), CreateRobotTemplateRelationFromRecord(), Get(), foreach(), RobotTemplateRelations(), Perpetuum.Items.Templates (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Load(), if(), Perpetuum.Bootstrapper.Modules, return(), switch(), NpcsModule

### Community 601 - "Entity (Community 601)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), switch(), if(), VisitTeleport(), ValidatePlayer(), VisitMobileTeleport(), TeleportUse()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, Update(), _presenceFactory(), GetPresences(), Factory(), LoadAll(), OnPresenceExpired()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), PresenceRow(), PresenceSnapshot, Perpetuum.AdminTool.Npc

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Perpetuum.Groups.Corporations, NotImplementedException(), Update(), Get(), Delete(), CreateVolunteerCEOFromRecord(), Insert()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), Find(), while(), Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder(), if()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, ResetDecayTimer(), OutpostDecay(), Perpetuum.Zones.Intrusion, if(), DoDecay(), OnUpdate()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Perpetuum.Timers, Reset(), TimeKeeper(), Update(), Start()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), IsNullOrEmpty(), default(), for(), action(), return(), Perpetuum

### Community 736 - "Entity (Community 736)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, Perpetuum.Zones.Scanning.Modules, ScanItems(), if(), BuildScanResultPacket(), foreach(), OnTargetScanned()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, GetTargetUnits(), CollectCoreConsumption(), foreach(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, OnApplyEffect(), OnPropertyChanged()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), Equals(), BlockingInfo(), SetFlags(), Perpetuum.Zones.Terrains, return()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), ToString(), Perpetuum.Services.Insurance, InsuranceDescription, if(), InsurancePayOut()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Extend(), TimeTracker(), ToString(), Update(), Reset()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), IsInRange(), Perpetuum, for(), GetAngle(), if()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, foreach(), DockAll(), catch(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), PerpetuumException(), if(), AddInfoToDictionary(), CreateTMCoin(), CreateASICoin(), Perpetuum.Services.ItemShop

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor(), AddProperty(), if()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, HandleRequest(), for(), Perpetuum.RequestHandlers.Zone, using(), ZonePlaceWall, if()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), LoadFromClone(), AddResearchCost(), AddEnablerExtension(), AddTechTreeRow(), Initialize(), Perpetuum.AdminTool.NewItem

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, CheckTradersAndThrowIfFailed(), catch(), lock(), HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeSetOffer()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithOptimalRange(), WithFalloff(), WithDamage(), WithExplosionRadius(), if(), WithAttacker()

### Community 603 - "Entity (Community 603)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, ApplySnapshot(), CreateNew(), RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnReloadClick(), InitializeComponent(), OnAddClick(), RobotTemplateRelationsView(), while(), OnSaveClick(), Perpetuum.AdminTool.Views

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, using(), MineralScanResultMove, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), HandleRequest(), CreateCorporationHangarStorage(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), using(), if(), HandleRequest(), CorporationVolunteerForCeo(), Perpetuum.RequestHandlers.Corporations

### Community 607 - "Entity (Community 607)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, foreach(), Command(), CheckArguments(), ToString(), Perpetuum, if()

### Community 606 - "Entity (Community 606)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, GateSetName, HandleRequest(), if()

### Community 604 - "Entity (Community 604)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, GetBalance(), OnBalanceUpdating(), CorporationWallet(), OnCommited(), SetBalance(), Perpetuum.Groups.Corporations

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckFieldTerminalRange(), CheckContainerType(), using(), StackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), RenewMapping(), ReleaseMapping(), DeletePortMapAsync(), catch(), CreatePortMapAsync(), foreach()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetValue(), GetArea(), SetValue(), SetArea(), Perpetuum.Zones.Terrains, ILayer

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), SuggestName(), Perpetuum.AdminTool.NewItem, OnCategoryFlagsChanged(), LoadFromClone(), BasicPanelViewModel(), OnDefinitionNameChanged()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), ClearVolunteer(), AddVolunteer(), catch(), Perpetuum.Groups.Corporations, TakeOverCeoRole(), using()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), TargetBlinderModule(), if(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), DoHarvesting(), AcceptVisitor(), RemoteControlledHarvesterModule(), OnAction(), Perpetuum.Modules

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), GetHashCode(), ExtensionBonus(), Equals(), Perpetuum.Services.ExtensionService, if()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, HandleRequest(), foreach(), using(), MineralScanResultDelete, Perpetuum.RequestHandlers, if()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, using(), Update(), Start(), catch(), Perpetuum.Accounting, foreach(), Stop()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), MissionLogList, HandleRequest(), GetMissionLog(), if()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), using(), Perpetuum.RequestHandlers, if(), foreach(), HandleRequest()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, GetAll(), CreateMtProductFromRecord(), Get(), Perpetuum.Accounting, MtProductRepository, if()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddLanguage(), TryAddKey(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, Load(), TranslationsViewModel(), Save()

### Community 600 - "Entity (Community 600)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Perpetuum.Bootstrapper.Modules, InitItems(), EntitiesModule, foreach(), NamedParameter(), Load()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartAsync(), MissionStartForRequest(), while(), using(), StartMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, MissionTargetRewardCalculator(), if(), PayAsArtifact(), PayReward(), Log(), PayQuantityAndReward(), PayAsMineral()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Perpetuum.Network, ITcpConnection, TcpConnectionEventHandler(), Send(), Disconnect()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), AcceptVisitor(), catch(), CreateInteractionBeam(), CreateSuccessBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), SubAmount(), Perpetuum.Common, ICentralBank, CentralBank, AddAmount()

### Community 599 - "Entity (Community 599)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel(), TestAsync(), var()

### Community 598 - "Entity (Community 598)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, using(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, if(), foreach(), HandleRequest()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), Perpetuum.Timers, TimerAction(), if(), CreateWithRandom(), _action()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, HandleRequest(), if(), using(), RobotTemplateAdd(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, ListenerHelper(), Perpetuum.Network, Start(), catch(), AcceptSocketCallback(), if()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, AddProperty(), SetupEffect(), if(), Perpetuum.Modules, IndustrialRemoteControllerModule(), CreateAndConfigureRcu()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), MineDetectorModule(), AddProperty(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, HasArtifacts(), Perpetuum.Zones.Artifacts.Generators, foreach(), GenerateArtifacts(), while(), GetNextArtifactType(), FindArtifactPosition()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), IExtensionReader, Perpetuum.Services.ExtensionService, GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetExtensions()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, Perpetuum.Robots, AcceptVisitor(), AddItem(), SendUpdateToOwnerAsync(), RobotInventory, ReloadItems(), RelocateItem()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, GetAll(), CachedReadOnlyRepository(), Get(), NotImplementedException()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), ZoneDrawRamp, RampSample, using(), PerpetuumException()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Undock, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), if()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), AppendTopScoresToPacket(), OnModuleUse(), Perpetuum.Zones.Intrusion

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, SeasonWizardWindow(), OnFinishOrNextClick(), if(), Close(), InitializeComponent()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, if(), EffectBuilder(), Build(), foreach(), WithDuration(), WithOwner(), WithPropertyModifier()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, Sender(), HandleRequest(), AddSafeSpawnPoint(), if()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, OnRemoved(), if()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, catch(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), Factory(), if()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), OnOkClick(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), OnCancelClick()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), HandleRequest(), SparkTeleportSet(), using(), Perpetuum.RequestHandlers.Sparks, PerpetuumException()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAllByAccount(), Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, GetAll()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers, GetHistory(), Factory(), CorporationLogger()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), switch(), Perpetuum, return()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Perpetuum.AdminTool.Common, ConvertBack(), if(), Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, if(), HandleRequest(), PerpetuumException(), using(), ZoneDecorDelete, Perpetuum.RequestHandlers.Zone

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SignInInfo(), SendQueueInfoToWaitingClients(), while(), lock(), if(), DequeueAccountInfo(), LoginQueueService()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, TradeBegin(), if(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SetupEffect(), SupportRemoteControllerModule(), Perpetuum.Modules, CreateAndConfigureRcu(), AddProperty(), if()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), PickRandomItem(), Perpetuum.Items, AcceptVisitor(), if(), LotteryItem()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), Perpetuum.Modules, AcceptVisitor(), if(), DoExtractMinerals(), OnAction()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, if(), CharacterExtensions(), Get(), Clear(), Perpetuum.Services.ExtensionService, Remove()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadRuleByName(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, if(), foreach(), LoadPlantRulesWithOverrides()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, EndResearch(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), return(), LoadItemAndResearchKit(), PerpetuumException(), if()

### Community 609 - "Entity (Community 609)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), foreach(), AddPresenceRowWindow(), InitializeComponent()

### Community 608 - "Entity (Community 608)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostModByED(), GetProductionCostByED(), ProductionCost, ProductionCostReader(), IProductionCostReader, Perpetuum.Services.ProductionEngine

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Create(), AnonymousProcess(), Update(), Stop(), Perpetuum.Threading.Process, Start()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, if(), Factory(), EnqueueProgressInfo(), AddKeys(), DeliveryHelper()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), CalculateValue(), if(), SpeedMaxProperty(), switch(), Perpetuum.Units.ItemProperties

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, GetAll(), Delete(), Add(), ISafeSpawnPointsRepository, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Update(), WriteSessionCountToDb(), Start(), SessionCountWriter(), Perpetuum.Services.Sessions, Stop()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, GetAll(), if()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), SetFriendSocialState(), Perpetuum.Services.Social, foreach(), GetFriendSocialState(), GetFriends(), RemoveFriend()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Get(), foreach(), Insert(), Update(), PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if(), GangSetRole(), HandleRequest()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): Mapping.cs, IsExpired(), GetHashCode(), Equals(), ToString(), switch(), Open.Nat, ShoundRenew()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRichestTile(), TryInvokeStrategy(), TargetRandomTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetPoorestTile()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), foreach(), AddFlockRowWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), GangKick(), HandleRequest(), if()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, Perpetuum.Zones.DamageProcessors, foreach(), CalculateAbsorbedDamage(), CalculateKersValue(), while(), TakeDamage(), ProcessFirstDamage()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), Perpetuum.Zones.Decors, GetServerPosition(), GetHomogeneousPosition(), FindQuaternionRotation(), DecorDescription, FindQuaternionRotationAndMirror()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, HandleRequest(), GangSetLeader(), Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), if()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), if(), HandleRequest(), GangLeave()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, if(), HandleRequest(), GangDelete(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), if(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), GetTerminalPositionsFromZone()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, InitializeComponent(), if(), AddLanguageWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), SendPacket(), ToCharacters(), Perpetuum.Players.ExtensionMethods, foreach(), SendEndProgressBar()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), GetAll()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationRentHangar(), using(), PerpetuumException()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), while(), SetLock(), if(), BuildPath(), CombatDroneAI(), SetPrimaryUpdateDelay()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, while(), SendReplyCommand(), OnQueueChanged(), ZoneEnterQueueService(), LoadPlayerAndSendReply(), if(), lock()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, RemoveProcess(), Stop(), UpdateLoop(), Start(), while(), Perpetuum.Threading.Process, AddProcess()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteInsurance(), IsInsured(), return(), if(), InsuranceHelper(), DeleteAndInform(), SendInsuranceListToCharacter()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), MissionSwitch(), CreateInteractionBeam(), GetUseResult(), CheckErrorAndOmitSwitchActive(), CanUseAndCheckError(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationVoteCast, using(), PerpetuumException()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Spark, ToDictionary(), foreach(), DeleteRelatedExtensions(), SetRelatedExtensions(), Perpetuum.Services.Sparks

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, using(), Perpetuum.RequestHandlers.Sparks, SparkSetDefault(), if(), foreach(), HandleRequest()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Update(), Start(), Perpetuum.Zones.Movements, if(), SelectRandomDirection(), RandomMovement()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, ReturnCorporationOwnderItems(), if()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), if(), Update(), Visit(), Perpetuum.Zones.NpcSystem.AI, TryActiveModule()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, if(), Entry(), CategoryFlagsCatalog(), Describe(), foreach()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, if(), HandleRequest(), ZonePutPlant, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Trashcan, Perpetuum.Containers.SystemContainers, IsItemTrashed(), Get(), MoveToTrash()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, ApplyEffectModifiers(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, if(), OptimalRangeProperty(), CalculateValue()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, HandleRequest(), foreach(), ExtensionRevert, using(), Perpetuum.RequestHandlers.Extensions, if()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CollectComponentsFromIndustrialMissions(), SetTargetDefinition(), ToDictionary(), ToString(), SetComponentsFromRunningTargets()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetApply(), foreach(), if(), HandleRequest()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, if(), GetByName(), AcceptVisitor(), return(), SystemContainer(), Perpetuum.Containers.SystemContainers

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), Visit(), PerpetuumException(), MissionLocation(), if(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DamageTakenEventArgs, DemobilizerEventArgs, CombatEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, foreach(), AcceptVisitor(), BlurTerraformingOperation(), if()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, Init(), for(), foreach(), if(), ProcessEnquedAreas(), ProcessStuff(), PBSHighwayHandler()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), if(), GetLineOfSight(), ExpiringLosHolder(), Perpetuum.Units

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, SetTargetPosition_ConfigTarget(), switch(), Log(), CheckTargetConsistency(), if(), ResetMyDictionary(), PerpetuumException()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), if()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, PerpetuumException(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers, ItemShopBuy

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), SignalParticipationAsync(), if(), MissionHandler(), foreach()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitLock(), VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking, ILockVisitor, LockVisitor

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, LogEventFormatter(), MarketTaxChangeLogger(), GetHistory(), Format(), Log()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, InterzonePresenceManager(), foreach(), Update(), Start(), Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), using(), CreateArtifactScanner(), BuildScanArtifactResultPacket(), foreach()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToItem(), ToPacket(), ToString(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToDictionary()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeAreaUpdated(), if(), CalculateSlope(), return(), SetValue(), Perpetuum.Zones.Terrains, OnAltitudeUpdated()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, Perpetuum.Containers, if(), AcceptVisitor(), Create()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnUpdate(), RemovePlayerInfo(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), IncrementPlayerScore()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, foreach(), ChangeModule(), EquipModule(), return(), InitModules(), IsRobotAllowed(), if()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootSnapshot, CreateNew(), ApplySnapshot(), NpcLootRow()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, Perpetuum.AdminTool.Npc, RefreshOriginalFromCurrent(), FlockSnapshot, ApplySnapshot(), CreateNew(), FlockRow()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), PresenceRepository(), Perpetuum.AdminTool.Npc, PresenceLoad

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, GetDestinationZones(), GetAll(), foreach()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, if(), IsBlocking(), GetNextState(), while(), ToDictionary(), PlantPhase

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Get(), CreateRobotTemplateFromRecord(), RobotTemplateReader, Perpetuum.Items.Templates, GetAll(), if()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, if(), foreach(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update(), MarketRobotPriceWriter()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, Stop(), SessionManager(), OnSessionAdded(), if(), GetByCharacter(), GetByAccount(), Add()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, OnMemberDead(), GetNextSpawnTime(), GetRespawnTime(), ToString(), ToDictionary(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, if(), GetDayState(), GameTimeInfo(), FromCurrentTime(), FromTime()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), SetCurrentWeather(), IWeatherService, Perpetuum.Zones, Perpetuum.Services.Weather

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, if(), GrowthState(), for(), GrowSpawnState(), NPCBaseSpawnState(), NPCBaseGrowthState(), OnSpawned()

### Community 596 - "Entity (Community 596)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnReloadClick(), OnAddClick(), NpcLootView(), InitializeComponent(), OnSaveClick(), while(), Perpetuum.AdminTool.Views

### Community 595 - "Entity (Community 595)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, DisplayException(), catch(), if(), foreach()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty(), Perpetuum.Modules, if(), ModifyValueByReactorRadiation()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Perpetuum.Services.Channels, Update(), Insert(), GetAll(), Delete(), IChannelRepository

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), DeleteTreeButNotRoot(), DeleteTree(), Perpetuum.EntityFramework, LoadOrThrow(), foreach()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, Load(), GetCommands(), CommandsModule, foreach()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, CreateUnit(), catch(), if(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, GetAll()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, LogMessage(), Format(), ChatLoggerFactory(), ChatLogFormatter, ChatLogEvent()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, VisitMineralLayer(), GenerateMineralNode(), Execute(), if()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToString(), Perpetuum.Services.Channels, HasRole(), ChannelMember(), ToDictionary()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, OpenSettings(), switch(), LoginViewModel(), LoginAsync(), Cancel()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, BuildFilteredList(), CategoryFlagsMask(), GetTierLabel(), return(), while(), MatchesAnyRoot(), Perpetuum.AdminTool.Packages

### Community 597 - "Entity (Community 597)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, foreach(), BitItem(), AttributeFlagsPickerViewModel(), ComposeValue(), Perpetuum.AdminTool.ViewModels, if()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), OnUnitTileChanged(), OnEnterZone(), AddLock(), AcceptVisitor(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem

### Community 605 - "Entity (Community 605)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, GetAll(), Delete(), Update(), Insert(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralNodeRepository

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), TechTreeService(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), while(), GenerateNoise(), foreach(), if()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Delete(), Add(), NpcSafeSpawnPointsRepository(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, MappingException(), catch(), BuildMessageBody(), BuildHttpWebRequest(), GetXmlDocument(), foreach()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), Npc(), SearchForMissionOwnerAndSubmitKill(), IsWalkable(), if(), EnqueueKill(), IsHostile()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Log(), IRoamingPresence, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), OnSpawned()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), CheckCapacityAndThrowIfFailed(), AcceptVisitor(), LimitedCapacityContainer, GetMaximalQuantity(), AddItem(), Perpetuum.Containers

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), GetRandomTargetPosition(), if(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), Perpetuum.Services.ProductionEngine.Facilities, GetFacilityInfo(), foreach(), GetAdditiveComponent(), GetMaterialMultiplier(), GetMaterialExtensionBonus()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, SetOutpost(), PopRelic(), if(), BuildAndAddToZone(), Perpetuum.Services.Relics

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifacts(), GetArtifactLoots(), if(), Perpetuum.Zones.Artifacts.Repositories

### Community 671 - "Entity (Community 671)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), Get(), LoadCorporateInfo(), GetAnyInfoDictionary(), Perpetuum.Groups.Corporations, FlushCache()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, if(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), while(), SetupEffect(), SetRenewRequired(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, switch()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, if(), CleanUp(), CharacterCleaner(), Perpetuum.Accounting.Characters, ProductionAbort(), MissionForceAbort()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, ILootGenerator, GetGenerators(), Generate(), GetInfos()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), Perpetuum.RequestHandlers.TechTree, using(), if(), HandleRequest(), foreach()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): Robot.cs, GetRobotComponent(), foreach(), CheckEnergySystemAndThrowIfFailed(), StopAllModules(), InitComponents(), ResetTimer(), if()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetAllActivePresences(), GetActivePresence(), INpcPresences, Perpetuum.Zones.NpcSystem, HasActivePresence(), GetNextPresence()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Perpetuum.Collections, Enqueue(), if(), while(), TryDequeue(), PriorityQueue()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, AcceptVisitor(), if(), Perpetuum.Zones.Training, return(), GetTrainingCorporation(), TrainingDockingBase()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, Factory(), DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), if()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, CalculateValue(), foreach(), if(), Perpetuum.Units, IsRelated(), UnitProperty()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateFromRecord(), CreateNpcBossAddSpawn(), NpcReinforcements(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, LogsToDictionary(), in(), ContainerLogEntry, ClearLog(), and(), Perpetuum.Containers, SaveToDb()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, AttackHostile(), Exit(), Perpetuum.Zones.NpcSystem.AI, SelectPrimaryTarget(), Enter(), Update(), ToActiveAI()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectFactory(), EffectEventHandler(), ApplyTo(), AppendToStream(), Update(), Perpetuum.Zones.Effects, OnTick()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, SetValue(), Rollback(), Perpetuum.Data, GetValue(), Commit(), Prepare()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), if(), Clamp(), IsInRange(), IsZero(), Mix(), IsApproximatelyEqual()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), ForceFactionStandings(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), return(), Perpetuum.ExportedTypes, EntityAttributeFlags(), HasFlag()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, if(), Dispose(), Create(), AnonymousDisposable()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, if(), ConvertBack(), Convert(), EnumIntConverter

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, HandleRequest(), catch(), CharacterCheckNick(), Perpetuum.RequestHandlers.Characters, if()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, Perpetuum.RequestHandlers.Zone, if(), ProximityProbeRemove, using(), HandleRequest()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), if(), GetCalibrationDefaults(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByDefinition(), foreach(), HandleRequest()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), CoTEffect, if(), SetCorePerTick(), Perpetuum.Zones.Effects

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), TrainingArtifactLootGenerator(), if(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), AccountDelete()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, AccountBan(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 811 - "Entity (Community 811)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), HasValue(), if(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 810 - "Entity (Community 810)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), if(), IntrusionSAPGetItemInfo, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Production, if(), ProductionInProgressCorporation()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), foreach(), HandleRequest(), MarketFlush(), Perpetuum.RequestHandlers.Markets

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Stop(), Start(), Perpetuum.Threading.Process, IProcess

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), GetArtifacts(), IArtifactReader

### Community 931 - "Entity (Community 931)"
Cohesion: 0.29
Nodes (7): LandMine.cs, CheckDeploymentAndThrow(), OnDead(), if(), UpdateVisibility(), IsDetected(), GetThis()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, InitializeComponent(), OnCloseClick(), Perpetuum.AdminTool.Views, PresenceFlocksWindow(), OnReloadClick()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), AddProperty(), if(), Module(), ApplyRobotPropertyModifiers(), foreach()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, OnGathererMaterial(), Perpetuum.Modules, GathererModule(), CalculateEp(), if()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, PerpetuumException(), Activate(), if(), Perpetuum.Items, RespecToken

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, IThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Clear(), Contains()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, ClearTrade(), GetTrade(), AddTrade(), Perpetuum.Services.Trading

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneSetLayerWithBitMap(), using(), HandleRequest()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Build()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, CorporationDropRoles, Perpetuum.RequestHandlers.Corporations, if(), using(), HandleRequest()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), ToGenxyString(), Perpetuum.EntityFramework, Position(), return()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Clear(), ChangeQueue, Add(), AddNewEntityName(), Perpetuum.AdminTool.Editing

### Community 822 - "Entity (Community 822)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), NpcPlaceSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AcceptVisitor(), OnAction(), OnError(), ModifyValueByReactorRadiation(), Perpetuum.Modules, AddProperty()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), if(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), if(), OnSpawned(), OnUpdate()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, using(), MissionReset(), HandleRequest(), if()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, IEnvironmentHandler, CollectEnvironmentFromPosition(), SampleEnvironment(), ListEnvironmentDescriptions(), Perpetuum.Zones.Environments

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountGet()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, if(), TeleportWorldTargetHelper(), GetWorldTargets()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, if(), ArenaRelic, PopRelic(), SetAlive()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, OnStateChanged(), Perpetuum.Host, HostStateService, if(), catch()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), if(), AccountOpenCreate(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), if(), EnergyStateFactory(), PBSArmorRepairerNode(), foreach(), ActiveEnergyState()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), foreach(), Perpetuum.Services.Looting, AddWithStack(), AddMany()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneDrawBlockingByEid()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, OnModuleDefinitionChanged(), CategoryFlagsMask(), RobotTemplateSlotViewModel(), PopulateModulePicks(), Perpetuum.AdminTool.ViewModels, while()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, commandMethod(), TryParseAdminCommand(), IsAdmin(), IsAdminCommand(), Perpetuum.Services.Channels.ChatCommands, CommandDelegate()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), ModifyCycleTime(), AcceptVisitor(), IntrusionScannerAmmo()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, DistanceConstants, if(), Perpetuum.Zones, GetEnumDictionary(), foreach()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), if(), ArmorHardenerModule, SetupEffect(), Perpetuum.Modules.EffectModules

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), if()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, action(), Perpetuum, using(), if(), for()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, CreateLongIDGenerator(), CreateIntIDGenerator(), LongIDGenerator(), IntIDGenerator()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), OnOkClick(), Perpetuum.AdminTool.Views, InitializeComponent(), AttributeFlagsPickerWindow()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, FlockConfigurationRepository(), cast(), if(), Delete(), GetAllByPresence(), GetAll()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentTake, using()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange(), CheckCombatState(), CheckActiveModules(), CheckContainerType()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), return(), CreateUnit(), DockingBaseHelper(), if(), GetAllPublicDockingBases()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Perpetuum, ToString(), Parse(), ToBytes(), Message()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), CreateBeam(), catch(), DoHarvesting(), if(), Perpetuum.Modules

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, if(), HandleRequest()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, OnSpawning(), if(), CheckReinforcements(), DoSpawning(), ExpireWave(), DoBeams()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), CachedTechTreeService(), Perpetuum.Services.TechTree, AddInfoToDictionary()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanBlockingByDefinition(), if(), foreach()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableLong(), Of(), Identifier(), OfNullableInt()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), Get(), Perpetuum.Accounting, IAccountRepository, GetBySteamId()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDelete()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountUnban(), PerpetuumException()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), GetFinishedAndLastMissions(), SelectAndStartRandomMission(), PerpetuumException(), SelectAndStartConfigMission(), TriggeredMissionStart()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateRequestHandler()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), OnEnterZone(), IZoneEffectHandler, AddEffect()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, OnRemoved(), if(), Perpetuum.Zones.Effects, OnTick()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), ITeleportDescriptionRepository, GetAll(), Perpetuum.Zones.Teleporting, Insert()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, UpdateGlobalPurchaseCount(), PerpetuumException(), GetAll(), CheckStanding(), if(), ItemShop()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, InsertToDb(), DeleteFromDb(), Converter, GetAllByCharacter(), Perpetuum.Groups.Corporations.Applications, Convert()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), SapAttackers(), SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), TransferItems(), SetOffer(), Perpetuum.Services.Trading, Factory(), GetItems()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, if(), RegisterCreator(), Perpetuum, TryCreate()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, InitializeComponent(), ConfirmSqlWindow(), Perpetuum.AdminTool.Views, OnConfirmClick(), OnCancelClick()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, _flockConfigurationBuilderFactory(), DirectPresence(), for(), LoadFlocks()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), HandleRequest(), if(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, ItemPacker, foreach(), if(), PerpetuumException(), Pack(), Perpetuum.Items

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), WithIDGenerator(), action(), Perpetuum.Zones.NpcSystem.Flocks, Factory(), FromDictionary()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), if(), OnSubscribe(), Perpetuum.Services.Daytime, Subscribe(), GetCurrentDayTime()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), SendDrawFunctionFinished(), GenerateRandomPointsOnly(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, CanApplyEffect(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), OnError()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, GetCharacterHighScores(), UpdateHighScore(), GetHighScores(), IHighScoreService

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), foreach(), if(), UpdateChannel(), ChannelManager(), LeaveChannel()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), if(), ProductionRemoveFacility()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), HandleRequest(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, using()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, CorporationInviteReply(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, if(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, HandleRequest(), using()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitGravelLayer(), VisitLiquidLayer(), while(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitOreLayer(), CompareTo()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByCharacter(), GetAllByDockingBase(), GetCommon(), Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, if(), HandleRequest(), ExtensionBuyEpBoost(), using(), Perpetuum.RequestHandlers.Extensions

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views, AddNpcLootRowWindow(), InitializeComponent()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitMobileTeleport(), VisitTeleport(), VisitMobileStrongholdTeleport()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), GetByTargetDefinition(), ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), ToDictionary(), if(), foreach(), Perpetuum.Zones.Teleporting

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetBaseEid(), GetAveragePriceByMarket(), CreateCollector(), IsVisible(), Perpetuum.Services.MarketEngine, InsertAveragePrice()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), WithPosition(), WithDuration(), WithTargetPosition(), if(), BeamBuilder()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, foreach(), Perpetuum.Zones.Intrusion, IncrementNpcScore(), IncrementPlayerScore(), OnDamageTaken(), OnTakeOver()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), IZoneUnitRepository, Delete(), Insert(), Perpetuum.Zones.ZoneEntityRepositories

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), foreach(), CheckPlayersInRange(), CheckInactivePlayers(), PassiveHackingSAP(), if()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), catch(), foreach(), ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Activate(), Perpetuum.Items, Initialize(), ServerWideEpBooster

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionFlush()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), for(), GoodiePack, Perpetuum.Services.Relay, if()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onNext(), _onCompleted(), AnonymousObserver(), _onError()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), Perpetuum.Zones.NpcSystem.Presences, IPresenceManager, CreatePresence(), AddPresence()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), Perpetuum.Zones, EnqueueMiningLog(), while(), Update()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), Repair(), Perpetuum.Items, foreach(), ItemRepairer

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, InsertMember(), NotImplementedException(), PerpetuumException(), if(), foreach(), GangRepository()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Argument(), Perpetuum, if(), PerpetuumException(), Check()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, CanApplyEffect(), AddProperty(), SetupEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, OnApplyingEffect()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, if(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), Remove(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRefinery, OutpostRepair, OutpostPrototyper, OutpostMill, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, OnPropertyChanged(), foreach(), ActivityTypeOption(), if(), ValidateStep1(), ScoringModeOption()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, GetInvites(), RemoveInvite(), AddInvite(), Perpetuum.Groups.Gangs

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, DisplaySlopesFromBuffer(), CalculateBufferOffset(), ExecuteTerraforming(), return(), if(), FillBufferWithCurrentAltitude()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), InitializeComponent(), if(), OnReloadClick(), Perpetuum.AdminTool.Views

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), HandleRequest(), CorporationSetMembersNeutral(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), GetAllActivePresences(), HasActivePresence(), GetActivePresence(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneDecorSet

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawAllDecors, catch(), foreach()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, foreach(), RemoveResearchCost(), RemoveEnablerExtension(), if(), HasDuplicatePointTypes(), RemoveTechTreeRow()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), SetSparkState(), SparkHelper(), if(), CreateSparksListMessage(), CreateUnlockedSparkFromRecord()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, foreach(), if(), NeuralyzerModule(), OnAction()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), Perpetuum.Accounting.Characters, GetCharacterIDs(), if(), ToCharacter()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), HandleRequest(), if(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRename()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, fixed(), Perpetuum.Threading, if(), while(), Update()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), ForceDockAdmin(), ForceDock

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), WithStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), foreach(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), PresenceFlocksViewModel()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, CharacterGetProfiles(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, FittingPresetSave(), HandleRequest(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), PerpetuumException(), AccountConfirmEmail()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetFlockLootInfos(), GetNpcLootInfos(), Perpetuum.Services.Looting, ILootService, GetIntrusionLootInfos()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), switch(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), NpcSetSafeSpawnPoint, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Perpetuum.Groups.Gangs, OnGangDisbanded(), RemoveInvite(), Stop(), foreach(), GetInvites()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, NormalFlock(), Log(), CreateMemberInZone(), ModifyRespawnMultiplier(), if(), RespawnAllDeadNpcs()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), using(), PollAnswer, Perpetuum.RequestHandlers, if()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), ProximityProbe, UpdatePlayerVisibility(), GetNoticedUnits(), OnUnitsFound(), Perpetuum.Zones.ProximityProbes

### Community 804 - "Entity (Community 804)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneItemShopList, PerpetuumException()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangInvite()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), CreateLayerPath(), ReadLayerAsByteArray(), MoveLayerFile(), Perpetuum.IO

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, for(), IsBlocked(), DamageToPlantOnArea(), if(), IsPassable(), ClearPlantBlocking()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), Perpetuum.Zones.PBS, CharactersRegisterHelper(), GetRegisteredCharacters(), GetMaxRegisteredCount()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), DbQuery(), foreach(), if(), ExecuteHelper(), SetParameter()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetCharacterHighScores(), UpdateHighScore(), GetHighScores(), HighScoreService, Perpetuum.Services.HighScores, where()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Get(), Perpetuum.Zones, GetNameByZoneId(), return(), ZoneStorage

### Community 818 - "Entity (Community 818)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), UpdateAllProperties(), Perpetuum.Modules.EffectModules, ShieldHardenerModule(), CreateEffect()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, ForceRemove(), Perpetuum.Groups.Gangs, if(), GangInviteInfo(), Update()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, if(), SocialDeleteFriend, using(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 959 - "Entity (Community 959)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Update(), UpdateHostile(), ToAggressorAI(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Perpetuum.AdminTool.Settings, Save(), if(), AppSettingsStore, Load()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), GetDamageBuilder(), FirearmWeaponModule(), Perpetuum.Modules.Weapons, CheckAccuracy()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, AdvanceTarget_WithQuantity(), WriteSuccessLog(), PerpetuumException(), if(), MissionTargetInProgress(), Advance_SimpleTarget()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, AnalyseReceivedResponse(), Receive(), Search(), ISearcher, Open.Nat.Discovery

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Insert(), Delete(), Update(), DefaultZoneUnitRepository()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), ReadMissionInProgressByRecord(), switch(), for(), if(), FindMyStructure()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, DivideTicks(), Divide(), Average(), Perpetuum, Max(), Min()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, if(), OnAction(), CoreBoosterModule(), Perpetuum.Modules, ConsumeAmmo()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, InitializeComponent(), OnCreateClick(), OnCancelClick(), Perpetuum.AdminTool.Views, NewTemplateWindow()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), ArmorRepairerBaseModule(), Perpetuum.Modules, AddProperty(), ArmorRepairModule(), AcceptVisitor()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, values(), InsertArtifact()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, for(), ZoneRestoreOriginalGamma

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), foreach(), GetAll(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), BuildStatusMessage(), ExpiringPBSDockingBase(), if(), SendMailStatusAsync(), using()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, GetDebugInfo(), CoreFromEnergyWell(), FeedWithItems(), PBSActiveObjectAction(), ToDictionary()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, IsActivePresence(), SetActivePresence(), DeactivatePresence(), INpcPresence

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, if(), values(), CorporationTransactionLogger, BuildCommand(), Perpetuum.Groups.Corporations

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, HandleRequest(), ProductionLineStart(), if(), Perpetuum.RequestHandlers.Production, using()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), AddTemplateRelationRowWindow()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetAccess, HandleRequest(), if()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Perpetuum.Zones.NpcSystem.AI, Visit(), ProcessNpcThreats(), BodyPullThreatHelper()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), foreach(), Perpetuum.Common, if(), LoadSettingsFromFile()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, foreach(), SelectRandomFlockByPresence(), if(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSelector()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), DebugInfo(), Exception(), DebugWarning(), Perpetuum.Log, Logger()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetDelete, using()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetTerritoryVisibility, if(), HandleRequest()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), foreach(), Perpetuum.RequestHandlers.Markets, MarketGetInfo, HandleRequest()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), if(), MissionStart(), using()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, foreach(), catch(), Exception(), Discover(), UpnpSearcher(), if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.29
Nodes (7): IState.cs, _onExit(), Perpetuum.StateMachines, _onEnter(), _onUpdate(), Create(), IState

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, if(), CorporationDocument(), CorporationDocumentConfig(), foreach(), DeleteAllRegistered(), ToDictionary()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, foreach(), for(), CreateTerrainDataFilename(), while(), LayerFileIO(), if()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), if(), Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, UnicastAddresses(), DnsAddresses(), Open.Nat.Utils, GatewayAddresses(), IIPAddressesProvider

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetZone(), SetSourceZone(), SetTargetTeleport(), SetSourceTeleport(), SetType()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if(), IntrusionSetDefenseThreshold, using()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), HandleRequest(), Perpetuum.RequestHandlers, GetMyKillReports, switch()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits(), GetDefinitionConfigDict(), HandleRequest()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Contains(), IIndustrialValueManager, Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Remove()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, GenerateArtifacts(), AddGenerator(), CompositeArtifactGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators

### Community 808 - "Entity (Community 808)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), if(), ChannelCreateForTerminals(), foreach()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, Perpetuum.Groups.Gangs, GetInvite(), foreach(), if(), RemoveInvitesByGang()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Add(), Update(), TimerList, Perpetuum.Timers

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, EnqueueHarvestLog(), while(), Perpetuum.Zones, HarvestLogEntry, Factory(), Update()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LOSResult, for(), GetAltitude(), Perpetuum.Zones, LineOfSight(), CylinderIntersection()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), CalculateCorePerTick()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), TerrainDegradeOperation(), Prepare(), DoTerraform(), Perpetuum.Zones.Terrains.Terraforming

### Community 857 - "Entity (Community 857)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), LoadAsync(), NavigateToSeason(), NewSeason(), OnPropertyChanged(), ShowPackagesPanel()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), GetAll(), CharacterFittingPresetRepository(), Insert()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, catch(), OnPropertyChanged(), RebuildPickItems(), if(), RefreshFilter(), foreach()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetDefaultPrice(), GetAveragePrice(), Perpetuum.Items, Factory(), GetAverageWorldPriceByComponents(), LoadPrices()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, KioskInfo, if()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice(), Perpetuum.RequestHandlers.Markets, HandleRequest(), PerpetuumException(), if()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), using(), TryGetRobotFromZone(), switch()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, Perpetuum.RequestHandlers.Characters, CreateCharacterWizardData(), HandleRequest(), CharacterWizardData(), LoadCwData()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, ContainsKey(), Contains(), Clear(), Perpetuum.Collections, TryGetValue(), CopyTo()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), GetPlayer(), Perpetuum.Zones, GetPlayerOrThrow(), GetCharacters()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, FromDelta(), IsBetween(), GetHashCode(), ToString(), return()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, PopRelic(), if(), incrementLifeSpan(), SetAlive(), SetLoots(), using()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if(), MatchesFilter(), CategoryFlagsPickerViewModel()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), using(), SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 806 - "Entity (Community 806)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), HandleRequest(), ZoneSetReinforceCounter, using(), Perpetuum.RequestHandlers.Zone

### Community 813 - "Entity (Community 813)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), PerpetuumException(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, Heuristic(), _calculator(), Calculate(), HeuristicCalculator()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnCancelClick(), AddKeyWindow(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, Log(), PerpetuumException(), if(), BuildCommand()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnBackClick(), while(), SeasonDetailView(), InitializeComponent()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService, Perpetuum.Services.TechTree, NodeUnlocked()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), Update(), ToAttackCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, LoadAccount(), if(), SignInSteam(), PerpetuumException()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), Perpetuum.Services.Looting, foreach(), GetInfos(), Generate()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), BaseGetMyItems(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, if(), using(), HandleRequest(), MissionDeliver()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), HandleRequest(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials, if()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), CorporationHangarPayRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), foreach(), using(), DrawEnvironmentWithMirrorAndTurns(), if()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, if()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), Equals(), if(), Perpetuum.Zones.Locking.Locks, AcceptVisitor()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), TechTreeInfoService, GetGroupInfos(), Perpetuum.Services.TechTree, GetPrices()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationSearch, PerpetuumException()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), OnRiftRemovedFromZone(), Update(), if(), while()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production, using()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), NewEntityWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), if(), ZoneForceDeconstruct

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnItemCountChanged(), OnNameChanged(), OnPropertyChanged()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, FromRecord(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo, InsertToDb(), if()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Commit(), Rollback(), InDoubt(), Perpetuum.Data, Prepare(), _onCommit()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), TechTreeResearch, foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), foreach(), GetInsurancePrice(), if(), InsuranceBuy(), return()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), Perpetuum.Modules, OnAction(), AcceptVisitor(), AddProperty(), ModifyValueByReactorRadiation()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, if(), SpreadAggro(), NpcReinforcementSpawner(), foreach(), CleanupAllAttackers(), UpdateAggro()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, if(), InitializeComponent(), LoginWindow(), PwdBox_PasswordChanged()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Sparks, using()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, Visit(), if()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), Init(), for(), Perpetuum.Services.ProductionEngine, ToDictionary(), Factory()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, using(), RemoveAmmo()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), Enter(), FillModuleActivators(), ToAggressorAI(), Update()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), CorporationDocumentOpen, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), ZoneExtensions, Perpetuum.Zones, FindContainerOrThrow(), FindContainer()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, if(), Perpetuum.Items.Helpers, LoadItem(), PerpetuumException(), LoadItemOrThrow()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, for(), if(), WriteChar(), WriteHexInteger(), GenxyWriter()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, CorporationBulletinModerate(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, StackTo, foreach(), catch(), HandleRequest()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), IntrusionEnabler(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), GetTagger(), ITaggable, Perpetuum.Units

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, Perpetuum.Zones.Terrains, for(), IsValidPosition(), if()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), TileScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), Perpetuum.Zones.Terrains.Materials, MaterialInfo, ItemInfo()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), Log(), DelegateLogger(), Perpetuum.Log.Loggers

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), IPresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, Get()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, StandingList(), HandleRequest(), if()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), HandleRequest(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Format(), Perpetuum.Log.Formatters, _formater()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailSend

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToDictionary(), ToString(), Perpetuum.Services.Social

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, BuildCommand(), if(), Perpetuum.Accounting.Characters

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using(), RobotTemplateBuild()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Clear(), Perpetuum.Zones.Beams, IBeamService

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), Perpetuum.Zones.Beams, GetBeamDelay(), GetBeamByDefinition()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), ZoneDrawBeam, Perpetuum.RequestHandlers.Zone

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, if(), ToString(), int(), GetHashCode()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, Artifact()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), HandleRequest(), CorporationRename(), Perpetuum.RequestHandlers.Corporations

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), if(), UpdateVisibility(), GetThis(), GetVisibleUnits()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, if(), Ping, HandleRequest()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocess()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionSpawnCPRG

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), Perpetuum.Zones.Effects, Build(), EffectPacketBuilder()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionUnrepairItem, using()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, return(), InitMedicine(), DecreaseMedicineAmount(), if(), WallHealerDeployer()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository, CreateOreNPCSpawn()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem, using()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), TransferData()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, SetKeepAlive(), fixed(), catch()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), TransportAssignmentSubmit, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules, ScanItems(), ItemScannerModule(), HandleOffensivePVPCheck()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Update(), TurretAI()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, SetID(), WithDefinition(), With(), FlockConfigurationBuilder(), Build()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), Perpetuum.Robots.Fitting, GetAll(), CorporationFittingPresetRepository()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, CopyFromStreamToArea(), IUpdateableLayer, CopyAreaToByteArray()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), PresenceManager(), if(), CreatePresence(), AddPresence()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, MailMoveToFolder, using(), HandleRequest()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), AddToDictionary(), Init(), Perpetuum.Zones.PBS.ProductionNodes, OnSave()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), PBSEnergyWell(), foreach(), if(), return()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, CheckSlope(), UpdateSlope(), SlopeLayer(), for(), UpdateSlopeByArea()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, ContainerLogger(), AddLogEntry(), if(), foreach(), WriteLog()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), LimitedBoxContainer, AcceptVisitor(), Perpetuum.Containers

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), FlockSummary, FlockLoad

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, PerpetuumException(), GenerateDeliveryHelpers(), DeliverSingleMission(), DeliverMissionByRequest()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Perpetuum.Containers.SystemContainers, Create(), DefaultSystemContainer, return()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), Build(), if()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), Perpetuum.RequestHandlers.Zone, if(), Visit()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), CustomRiftConfigReader(), if(), Destination(), CustomRiftConfig()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, if(), IsPassed(), GlobalTimer()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, PollGet

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, GetLootItemBuilder(), IArtifactLoot, ArtifactLoot()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, foreach(), Perpetuum.Robots, RobotSetup(), if()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, if()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), Perpetuum.Services, Update(), ArtifactRefresher

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, DetectionModule(), AddProperty()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, SendStateToClient(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, RedeemableItemActivate(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, RequestStarterRobot, using(), HandleRequest()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete, using()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, if(), Perpetuum.Zones.PBS, PBSObjectSaver(), Update()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), Perpetuum.Zones.Movements, NullMovement, Start()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadCloneExtendedAsync(), LoadAsync(), Perpetuum.AdminTool.NewItem, IN()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), Insert(), if(), Perpetuum.Robots.Fitting, Delete()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Build(), while(), Perpetuum.Zones.Terrains, Generate(), IsPassable()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, if(), HandleRequest()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, AdminCommandData, Create(), CommandArgs()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): Zone.cs, if(), UpdateUnits(), UpdateSessions(), MeasureUpdate(), foreach()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, MassMailOpen, using(), HandleRequest()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), OnPresenceExpired(), OnFlockRemoved(), InterzonePresence(), if()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), CorporationHangarListAll(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, Kill(), EjectCargo(), IsHostile(), IndustrialTurret(), if()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), DirectionalScannerAmmo, if()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, NpcEgg, OnSummonSuccess(), Initialize()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), ProductionScaleComponentsAmount(), Perpetuum.RequestHandlers.Production, using()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), if(), HandleMessage()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentRetrieve

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), HandleRequest(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, HandleRequest(), CharacterNickHistory, foreach(), Perpetuum.RequestHandlers.Characters

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), ExtensionCategoryList()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), CheckBlockingAndThrow(), Deploy(), Perpetuum.Zones.Gates

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, GetWinnerCorporationEid(), OnDead(), if(), DestructionSAP(), AppendTopScoresToPacket()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, ProcessDamage(), OnRequipUnit(), lock(), if(), DamageProcessor()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), OnStartup(), Perpetuum.AdminTool, Shutdown()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerAreaUpdated(), LayerUpdated(), Perpetuum.Zones.Terrains, INotifyLayerUpdated

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Modify(), ItemPropertyModifier(), switch(), Create(), if()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, Builder(), TransactionLogEventBuilder(), TransactionLogEvent

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), using(), ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitPropertiesUpdatePacketBuilder(), foreach()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, GetMaterialLayer(), Perpetuum.Zones.Terrains, GetLayerByType()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, if(), ZoneKillNPlants, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, LazyLookup(), GetEnumerator(), Contains()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CheckGlobalLimit(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CreateTargetItem(), ToDictionary()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, if(), LoadAveragePrice()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DrillerModule(), DoExtractMinerals(), CheckEnablerEffect(), if(), foreach()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), return(), if(), HasAccess(), foreach()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsGet

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), FindSpawnPosition(), SpawnRift(), RiftManager(), PvpRiftSpawnPositionFinder()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Log(), ColoredConsoleLogger(), Perpetuum.Log.Loggers

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, ToDetailedDictionary(), ToSimpleDictionary(), MassMail

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), Perpetuum, if(), foreach()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Enter(), ToGatheringIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInProgressHandler(), if()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, InactiveAI(), Enter()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage(), if()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, Perpetuum.Modules, OnError(), AcceptVisitor(), OnAction(), AddProperty()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, Perpetuum.RequestHandlers, using(), SignOut, HandleRequest()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteApplication, if()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GenerateConfigMissionOptions()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), GetRifts

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), Perpetuum.RequestHandlers.Gangs, GangCreate(), HandleRequest()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations(), if(), foreach()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), ToDictionary(), if(), Perpetuum.Services.Sparks

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, DoGiveExtensionPointsToAccounts(), Perpetuum.Services.ExtensionService, GiveExtensionPointsService, WasExtensionPointsCheckToday(), Update()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, GangInfo()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, SelectSpawnPosition(), Visit(), UndockSpawnPositionSelector

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), LoadMaterials(), Perpetuum.Zones.Terrains.Materials, GetMaterialInfo()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSearch, HandleRequest()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), Perpetuum.Converters, _converter(), DelegateConverter()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSetAvatar

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionTarget()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram(), foreach(), if()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), RemoveMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), HandleRequest(), using()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue(), GetValueByPlantType(), switch()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), GenxyException(), switch(), CanUse(), if()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), IRoamingPathFinder, FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, StopProcess(), foreach(), catch(), ProcessManager(), if()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, Perpetuum.RequestHandlers.Production, ProductionHistory, HandleRequest(), if()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxChange

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, HandleRequest(), using(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, SendReimburseInfo(), PBSGetReimburseInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, using(), ProductionCancel(), HandleRequest()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), GetAltitude(), return(), Perpetuum.Zones.Terrains, IAltitudeLayer

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, BaseGetInfo(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), AddInvite(), GangInviteService(), if(), Start()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, PerpetuumException(), if(), CreateDeployableItem(), CanDeploy(), Perpetuum.Deployers

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, ToDictionary(), Create(), Validate(), Build()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, if()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), RelicLootGenerator(), RelicLootItems(), GetLootItemBuilder(), if()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Perpetuum.Accounting, ToDictionary(), Account

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), Perpetuum.Items, GetByDefinition(), DefaultPropertyModifierReader

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, GetOrAddCorporation(), Perpetuum.Groups.Corporations, Factory(), switch(), HandleCorporationCommand()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetCenter(), GetRandomPosition(), Perpetuum, Point(), Ground()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, Perpetuum.Zones.PBS, OnUpdate(), LazyInitCycleTime(), PBSActiveObjectAction(), PBSActiveObject()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, RobotTemplatesModule, Load(), CachedRobotTemplateReader()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, using(), ForceStanding()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, CorporationVoteStart, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, Perpetuum.AdminTool.Settings, if(), BuildConnectionString()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetList

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), Perpetuum.Deployers, CanDeploy(), AreaBombDeployer()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, LogExceptions(), if(), catch()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, Perpetuum, ToString(), FromLength(), return(), GetHashCode()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), HandleRequest(), if()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, if(), PrintDebug(), foreach(), IsInAssignment(), GetLootItems()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): Observer.cs, OnError(), Dispose(), Observer, Subscribe(), Perpetuum.Reactive

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), GiftOpen()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotPlace, HandleRequest()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), Perpetuum.RequestHandlers, RedeemableItemList(), HandleRequest()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), MissionArtifactGenerator(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, ProductionDecalibration(), ProductionComponent(), Init(), ItemResearchLevelFilter()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), ArgumentNullException(), IsTrue(), IsNotNull(), Open.Nat.Utils

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), TryGetWeatherMessage(), HandleMessage(), GetEffect(), Perpetuum.Services.EventServices.EventProcessors

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, UpdateNews, using(), HandleRequest()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), GetHashCode(), Node(), Perpetuum.Zones.NpcSystem.AI

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, GetNames(), for(), return(), if(), ToEnumerable()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder, HandleRequest()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), GetInfos(), NullLootGenerator, Perpetuum.Services.Looting

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, SetDecor(), if(), catch(), DecorHandler(), return()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), HandleRequest(), TradeRetractOffer(), Perpetuum.RequestHandlers.Trades

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), ZoneSOS(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCleanUp(), foreach()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, GetContainersWithItems(), GetOrThrow(), Container

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), InvokeAsync(), GetWebResponse(), if(), using()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), Perpetuum.Builders, AnonymousBuilder(), Build()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), foreach(), Perpetuum.Groups.Corporations, Update()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), Perpetuum.EntityFramework, ToDictionary(), DefinitionConfig()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Perpetuum.Items, Visit(), Unpack()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), StackSelection, using(), Perpetuum.RequestHandlers

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, SentryTurretIdleAI(), if()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), PerpetuumException(), CreateFromRecord(), if(), NotImplementedException()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, SparkExtensionsReader, foreach()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), Perpetuum.Services.RiftSystem.StrongholdRifts, return(), Update(), foreach()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, switch(), CheckDockedState(), Create(), IContainerAccessChecker

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), Log(), Perpetuum.Log.Loggers, CompositeLogger()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, if(), MissionResolveTest(), HandleRequest()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, using(), HandleRequest(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic, using()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), MarketStateRequestHandler(), GetMarketState(), Perpetuum.RequestHandlers.Markets

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), Threat()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), RefreshThreat(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), if(), ItemCountOnZone(), Perpetuum.RequestHandlers

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge(), HandleRequest()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, Perpetuum.RequestHandlers.Zone, HandleRequest(), switch()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances(), GetStanding()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), catch(), PlayerMoveChecker(), if(), Dispose()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, using(), HandleRequest(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), catch(), GetStaticZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, Perpetuum.Accounting.Characters, SetCredit(), GetCredit()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, Convert(), ConvertBack(), InverseBoolConverter

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), Update(), RunTask(), FindNextRoamingPosition()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI(), Enter()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), EquipAmmo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, Size(), CalculateGridSize(), Grid

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, ActiveEnergyState(), EnergyStateFactory(), PBSFacilityUpgradeNode(), WarmUpenergyState(), if()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, Perpetuum.RequestHandlers.Missions, MissionGetOptions(), if(), HandleRequest()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, while(), RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, IsGroundTypeFilled(), PickRandom()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToRetreatIndustrialDroneAI(), Update()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, Activate(), ToDictionary(), GetTeleportDescriptions(), AcceptVisitor()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, CalculateValue(), if(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), if(), ApplyFieldEffect()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), ToString(), ExtensionInfo(), Perpetuum.Services.ExtensionService

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, toDictionary(), Perpetuum.Services.Mail, if()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationGetDelegates

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionMergeResearchKitsMulti()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, HandleRequest(), ProductionRefine(), Perpetuum.RequestHandlers.Production, using()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy, using(), HandleRequest()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, if(), Perpetuum.Services.Relay, ServerInfoService(), Update()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToDictionary(), VolunteerCEO, Perpetuum.Groups.Corporations, ToString()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), ZoneDecorLock, using(), Perpetuum.RequestHandlers.Zone

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand(), HandleRequest()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), GetExtensionHistory(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, using(), MissionStartFromZone(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), RegisteredPlayer(), OnPeriodOver(), AlarmSwitch(), if()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), Init(), RandomFlockReader

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, using(), HandleRequest()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), RelicsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, foreach(), GenerateTerritoryDictionary(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), Exit(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ReturnToHomePosition()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset, HandleRequest()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, GetArtifacts(), CompositeArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, AddReader()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), IArtifactRepository

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), Perpetuum.Modules.EffectModules, AcceptVisitor(), OnStateChanged(), CanApplyEffect()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, HandleRequest(), using(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos(), CachedTechTreeInfoService()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, TryGetPlayer(), ZoneManager, Perpetuum.Zones, IZoneManager, GetPlayer()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetNodes(), GetGroupInfos(), ITechTreeInfoService, Perpetuum.Services.TechTree

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, PBSFeedableInfo, if(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Update()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), while(), Query(), Perpetuum.Collections.Spatial, foreach()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, JumpAnywhere()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Start(), if(), Stop(), Perpetuum.Threading.Process

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Packet(), Build(), Perpetuum.Players

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), RealMaxSlotsPerCharacter(), Reprocessor(), CollectReprocessSession(), if()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, GetStrongholdTargets(), Perpetuum.Zones.Teleporting, foreach(), StrongholdTeleportTargetHelper()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, ToEnumerable(), return(), while()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), Gift(), LootInfo(), Perpetuum.Items

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), FieldEccmEffectGenerator(), if(), GetTargetsByPosition(), ApplyFieldEffect()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility(), catch(), using(), OnPBSStopFacility()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Perpetuum.Items, Activate(), CalibrationCapsuleRecord()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), ApplyMiningAmountModifier(), CalculateValue(), Perpetuum.Modules, AddProperty()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), GetZoneInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, EntityFactory(), Create(), if()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, ProductionLineDelete(), HandleRequest(), using()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), GoodiePackRedeem()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs, HandleRequest(), if()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, TryInvokeCommand(), AdminCommandRouter(), ParseAdminCommand(), if(), WriteLogToDb()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailDelete

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), GetMember(), SendToOne(), Channel(), if()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneUploadScanResult()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), GetHashCode(), PBSConnection(), if(), WriteLog()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, HandleRequest(), Perpetuum.RequestHandlers, foreach(), EpForActivityDailyLog

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit(), if()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationPayOut

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), MissionAdminListAll(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Init(), if(), EPBonusEventService(), Dispose(), using()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): EventListenerService.cs, NotifyListeners(), if(), lock(), PublishMessage(), EventListenerService()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, OnPropertyChanged(), catch(), if(), foreach(), TryAdd()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, using(), Dock, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), ExtensionFreeLockedEp(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), using(), MailOpen, Perpetuum.RequestHandlers.Mails

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Remove(), ICharacterExtensions, Get()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, GetDynamicTemplateDefinition(), IsDefinitionDynamic(), OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), WreckBeamBuilder(), Build(), Perpetuum.Units

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetBaseDeconstruct

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategy, DoTeleport(), ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, AddNews, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), ProximityProbeSetName()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), AggressiveBehavior(), Create()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherEventListener(), Perpetuum.Services.Weather, _onNext(), WeatherMonitor()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, HandleRequest(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntryDelete(), if()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetNote

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, foreach(), while(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, CachedRobotTemplateReader(), Init()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnBuild(), ToDictionary(), OnValidate(), Perpetuum.Items.Templates, CreateFromDictionary()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), ZoneDrawDecorEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, UseItem(), Perpetuum.Zones.Training, if()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Perpetuum.Zones.Artifacts, ToDictionary(), Artifact()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), Perpetuum.Services.Seasons, ISeasonService, RecordActivity()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Wallet(), Perpetuum.Wallets, ToString(), OnCommited(), GetBalance()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), FiniteStateMachine, Perpetuum.StateMachines, Update()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), TrainingRewardRepository(), Perpetuum.Zones.Training.Reward

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, IPropertyModifierCollection, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetEnablerExtensions(), if(), ExtensionReader(), GetAllRaceExtensions(), GetCharacterDefaultExtensions()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, GetCharacterSocial(), SocialService, Perpetuum.Services.Social, if()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), IRequestHandler, Perpetuum.Host.Requests, HandleRequest()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), if(), ItemPriceHelper(), foreach(), Visit()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, randomQuantity(), ToString(), ToDictionary(), GetHashCode()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Mails, MailUsedFolders

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), Perpetuum.Modules, GangModule(), AddProperty()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages, NpcMessage()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, IsRelated(), foreach(), AddEffectModifier(), CalculateValue()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), using(), TransportAssignmentGiveUp, Perpetuum.RequestHandlers.TransportAssignments

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), Perpetuum.RequestHandlers, ZoneCopyGroundType(), HandleRequest()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionReset, HandleRequest()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, Perpetuum.Zones.Blobs, IBlobHandler, UpdateBlob(), ApplyBlobPenalty()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, return(), ValidateMessage(), TryGetValidPosition()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), Perpetuum.Modules.Terraforming, CreateBeam(), OnAction(), ConsumeAmmo()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, GetRandomPos(), FindClosestWalkable(), Perpetuum.Zones.Finders.PositionFinders, Find(), CheckResult()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Scanner(), Perpetuum.Zones.Scanning.Scanners, Factory()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, AcceptVisitor(), if()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), Perpetuum.RequestHandlers.Channels, ChannelCreate(), HandleRequest()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, PopulatePicks(), LoadFromGenxy(), RebuildSlots(), foreach(), if()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), UpdateControlInfoWithinRange(), ProcessCircleHardEdge(), for(), if()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), CheckConsistency(), PlantRule(), GetBlockingHeight(), return()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), OnUpdated(), OnUpdating(), for(), OnAreaUpdated()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), WithinRangeOfNPCBase()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, LayerVisitor, MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), VisitLiquidLayer()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, foreach()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, NpcLootRepository(), while(), LoadAllAsync(), Perpetuum.AdminTool.Loot

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Perpetuum, HandleRemovedCacheItem(), foreach(), Clear(), DateTimeOffset()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, ArtifactScannerAmmo(), if()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), if(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationCreate()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, SendReimburseInfo(), HandleRequest(), if()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, SetCredit(), GetCredit()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, AcceptVisitor(), Activate(), ToDictionary(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, HandleRequest(), CorporationHangarLogClear, Perpetuum.RequestHandlers.Corporations, using()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), SelectActiveRobot(), Perpetuum.RequestHandlers, using()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, using()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertStats, using()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant(), IPlantHarvester

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), HighScore(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Generate()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties, ArmorMaxProperty()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService, Update()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, Perpetuum.AdminTool.NewItem, public()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), if(), LoadChassisBonusesAsync()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), if(), NormalRoamingPathFinder(), Node()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), WriteHarvestLogToSql(), if(), foreach()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, HandleRequest(), NewsCategory()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), if(), Open.Nat.Upnp.Messages.Responses

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), Trade(), foreach(), if()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, if(), ArgumentNullException(), GetObjectData()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), OnValidate(), ItemTemplate(), if()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), Perpetuum, if()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, if(), CreateAndConfigureRcu(), SetupEffect()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), Perpetuum.Modules, AddProperty(), AcceptVisitor()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), if(), Update()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, HasFreeSlot(), DeselectCharacter()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), if(), Perpetuum.Zones.NpcSystem

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), Effect(), if(), OnRemoved()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteList

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, GetEnumerator(), Remove(), LazyDictionary(), Add()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), MissionListRunning(), Perpetuum.RequestHandlers.Missions

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), WriteLog(), ToInactiveAI(), Exit()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, DefaultLogEventFormatter, Format(), switch(), Perpetuum.Log.Formatters

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), UpdateVisibility(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityInfo()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLineQuery()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), Position(), ToArea()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, GetNextPresence(), NotImplementedException(), for(), NpcReinforcements()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, HandleRequest(), Perpetuum.RequestHandlers, GetDistances

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, Open.Nat.Upnp, if(), UpnpNatDeviceInfo()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), ArtifactLootItems(), foreach(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), PBSEgg(), if(), DoSummon()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, foreach(), GetAlliedTurretsByPlayers(), GetGangMembersByGangId()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), IsPresenceInSpawningState(), Update()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, CompareTo(), return()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, HandleRequest(), Perpetuum.RequestHandlers

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelMyList()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), if(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), Perpetuum.Services.MissionEngine, catch(), for()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): Mill.cs, return(), foreach(), if(), EndMassProduction()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, EPBonusEvent(), HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), ToDictionary(), IsEnoughCapacity(), if()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), MissileWeaponModule(), ExplosionRadiusProperty(), if()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, SetupEffect(), CreateAndConfigureRcu(), if(), Perpetuum.Modules

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), Set(), return(), if()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), if(), NewItemRepository(), while()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), for(), if(), CollectEnvironmentFromPosition()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes, CreateDeployableItem()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnAction(), OnTargetScanned(), if(), GetProbability()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefineQuery()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), SetPrimaryDwellTime(), InitSelector(), Perpetuum.Zones.NpcSystem.AI

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), if(), WriteMiningLogToSql(), foreach()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Perpetuum.Zones.Movements, foreach(), Update(), Start()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity, EntityAttributeFlags()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, CreateDeployableItem(), PBSDeployer()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListApplications, HandleRequest()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), GetUnitInfo(), Perpetuum.Zones.CombatLogs

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, foreach(), Create(), Build()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, AccountEpForActivityHistory(), HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, GetNext(), ModuloBasedSelector()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), SendMail(), MailEventReport(), if()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, SignInRequestHandler(), LoadAccount(), HandleRequest()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), IsHostile(), LockHostile()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Update(), Perpetuum.Zones.Terrains, Factory()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetInvolvedCorporation(), SetContainer(), SetCorporation(), SetItem()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), if(), GetCalibrationDefault(), GetResearchLevel()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), Perpetuum.Zones.Environments, EntityEnvironmentDescription

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), GetAll(), VolunteerCEORepository(), PerpetuumException()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), VolunteerCEOService(), if(), GetExpiredVolunteers()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), Log(), BufferedLogger(), Perpetuum.Log.Loggers

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Build(), Perpetuum.Builders

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, IsMember(), if()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), if(), SendUpdateToOwner()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, NotifyClient(), if(), SetPauseInFacility(), foreach()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), if(), foreach()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), if(), AccountCreditHandler(), ProcessCreditQueue()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Build(), Perpetuum.Robots, GetOrThrow()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), GetDeployerItemDefinition(), Perpetuum.Deployers

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone(), foreach()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, if(), Perpetuum.Units

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), FilterWhoBlockedMe(), Perpetuum.Services.Social

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, GetCharacterSocial(), ISocialService, Perpetuum.Services.Social

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), Perpetuum.EntityFramework, Clear(), if()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, ContainerAccessChecker(), CheckAccess(), if(), Visit()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, Perpetuum.Data, DataRecordStepper()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), ContainerHelper(), if(), GetWithItems()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using(), foreach()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), ICoreRecharger, Perpetuum.Units

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), Perpetuum.Services.Sparks, SparkExtension

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), catch(), FreeRoamingPathFinder(), Node()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), Perpetuum, foreach()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Extension(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), Perpetuum.Zones.Terrains, if(), for()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeCancel()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityDescription(), HandleRequest()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Perpetuum.Services.Weather, getWeatherState(), Update()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GenerateArtifacts(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), if(), CombatDrone(), IsHostile()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), AmmoProperty(), Perpetuum.Items.Ammos

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, ZoneRemoveObject(), HandleRequest()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), foreach()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer(), Terrain

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), _characterFactory(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, catch(), GetDictionary(), ICustomDictionary

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), Create(), AnonymousEnlistmentNotification(), _onCompleted()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Get(), Perpetuum.Services.Sessions, Contains(), ISessionManager

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed, HandleRequest()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, HandlePBSEvent(), Perpetuum.Zones.PBS

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), GetZone(), foreach(), if()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetMoodMessage

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketItemList()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), LockingTimeProperty()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionResearchQuery()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetExternalIPAddressRequestMessage

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), CreateAndAddFlock(), DoStrictDefinitionFlocks(), DoSelectNpcsFromPool()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), Perpetuum, GetCommandByText()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MtProductsModule

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), if(), NotOfTypeHolder(), GetEnumerator()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, HighScore(), ToDictionary()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), TryGetPlayer()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, GiveExtensionPointsToAccounts(), if(), InformAffectedCharacters(), foreach()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEntityChangeState

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, NullArtifactGenerator

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), Perpetuum.Modules, GetModifiers(), if()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetPassword()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), return(), ToInsertString(), Perpetuum

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, Perpetuum.RequestHandlers, HandleRequest()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateArmorByPercentage(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, using(), foreach()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, CreateMessageToClient(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, ToDictionary(), StandingLogEntry

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentMonitor

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ProductionItemInfo(), ToDictionary()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, IRiftManager, Update()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetBlockTrades

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterGetNote, HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, HandleRequest(), switch(), Perpetuum.RequestHandlers.Socials

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), DeletePortMappingRequestMessage()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), ExtensionPoints, Perpetuum.Services.ExtensionService

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage(), ToXml()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), ConvertTilesToList(), Perpetuum.Zones.Environments, EntityEnvironmentDescription()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), using()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), catch(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, AlarmStart, HandleRequest()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, ItemSupply(), foreach(), GetSuppliedItem(), if()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, GetRandom(), Add()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, Perpetuum.Accounting.Characters, ToDictionary()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), MarketSetState(), Perpetuum.RequestHandlers.Markets

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), CharacterSetCredit, Perpetuum.RequestHandlers.Characters

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), OnCommited(), Perpetuum.Data, catch()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), if(), Perpetuum.Data

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), Perpetuum.AdminTool.Entities, if(), while()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), Perpetuum.AdminTool.Data, catch()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, GetMyHighScores(), HandleRequest()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), Perpetuum.RequestHandlers, FreshNewsCount

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetReputation()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange(), StripPartRefKeys()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, ILogger, Log()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, ILogEventFormatter, Format()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, ConsoleLogger(), Log()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, Perpetuum.Services.ProductionEngine, GetDecalibration()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), GetDecalibration(), if(), foreach()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, GetJoinChannelData(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), ServerShutDown(), Perpetuum.RequestHandlers

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), BuildPacket(), Perpetuum.Zones.Locking

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), for(), DrawRamp(), if()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMoveUnit()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Perpetuum.Host.Requests, Request

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessReceivedRawData(), OnProcessOutputPacketData(), for()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, return(), if(), Perpetuum

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, ToHomeAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, if(), Collect(), Factory(), Perpetuum.Services.ProductionEngine

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), if(), ConsumeAmmo(), Perpetuum.Zones.PBS

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), Perpetuum.Services.Daytime, GameTimeObserver()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), GetByLevel(), return(), if()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, TransferToConnections(), ICorePumpHandler, AddToDictionary()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), EffectsModule, Perpetuum.Bootstrapper.Modules

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), AutoActivatedTypesModule

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), Perpetuum.Items.Templates, OnBuild(), OnValidate()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), OnBuild(), if(), Perpetuum.Items.Templates

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): SeasonLeaderboardRewardRow.cs, SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), if()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, Perpetuum.RequestHandlers, HandleRequest()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, foreach(), switch(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), Perpetuum, return(), if()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), CreateRobotFittingPresetFromRecord(), Get(), DeleteById()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, AnonymousObservable(), _onSubscribe()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), foreach(), StartRetreatPath(), if()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, if(), WriteLog(), ReturnToHomePosition(), AttackCombatDroneAI()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), IEntityVisitor, Perpetuum.EntityFramework

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, OnGathererMaterial(), GenerateHeat(), using(), foreach()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ConvertTo(), CorporationApplication(), ToDictionary()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmo(), MiningCycleTimeModifierProperty(), MiningAmmoModifier(), if()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), ProductionComponentsList(), Perpetuum.RequestHandlers.Production

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): SeasonTierRow.cs, SeasonTierRow.cs, OnSelectedPackageChanged(), if(), Perpetuum.AdminTool.Seasons

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, Perpetuum.Groups.Alliances, ToDictionary()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.40
Nodes (5): Hostile.cs, CompareTo(), return(), AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGlobalAveragePrices()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, LoggerCache(), ILoggerCache

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), if(), EffectModule(), SetupEffect()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, ContainsOrEquals(), ParentOf(), CategoryFlagsNode

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, PropertyModifierCollection(), Combine()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), AnonymousState(), Exit(), Update()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), UpdatePoints()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorAdd(), HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnAction(), switch(), OnRepair()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Perpetuum.Items, Paint()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), IRobotTemplateRepository, Perpetuum.Items.Templates

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest(), using(), HandleRequest_old(), Perpetuum.RequestHandlers.Extensions

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate(), BlobEmitterUnit

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), GetGenericPortMappingEntry(), Open.Nat.Upnp.Messages.Requests

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), IntrusionSetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, GetPropertyModifiers(), DefaultItemPropertyModifiers()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), Behavior(), NeutralBehavior()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralExtractor(), MineralDistance(), if(), for()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, IArtifactLootGenerator, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelList()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SendProgressToPlayer(), if(), SiegeItem()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), IDynamicProperty, Perpetuum.EntityFramework

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, ISparkExtensionsReader

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnDispose(), OnNext(), OnCompleted()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, SparkTeleport, ToDictionary(), Perpetuum.Services.Sparks.Teleports

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, Points(), ToDictionary()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), Perpetuum.Accounting.Characters, SetInvolvedCharacter()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), Perpetuum.Accounting, EpForActivityLogger

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, ToDictionary(), Perpetuum.Services.Trading, GetTradeInfo()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), Perpetuum.AdminTool.Editing, ComputeDeleteChanges(), ComputeChanges()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDeselect()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, HandleRequest(), DecorCategoryList

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, Get(), CreateSparkFromRecord(), foreach()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, using()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionServerInfo()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoSet(), HandleRequest()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoGet()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, DoNextRound(), NextRoundProduction()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEffects()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, using()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), lock(), CleanExpiredThreats(), foreach()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePBSTest

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), if(), CorporationHandler()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, OnSpawned()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), Perpetuum.Players, while()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCheckRoaming

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), CreateNewSteamAccount(), SteamListAccounts()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, if(), OnPickAttributeClick(), OnRemoveStatClick()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), if(), GetStandingServerEntityToPlayerHierarchy()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), HarvestingAmountModifierProperty(), AddEffectModifier()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), if(), SetupEffect()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), if(), OnStateChange()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), TimedProcess(), Update()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), if(), NpcStateAnnouncer()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), CellCoord(), if()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), OnFlushing(), Flush()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Perpetuum.Zones.Movements, Start()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), RiftsModule, Perpetuum.Bootstrapper.Modules

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), ItemShopEntry(), PerpetuumException()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), SaveLayer(), if()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), DateTimeRange(), Equals()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), GuardIndustrialDroneAI(), ToGatheringIndustrialDroneAI()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), ToString(), OnPropertyChanged()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveToDb()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), while(), for()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), if(), Get()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), Visit(), if()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), if(), ExtensionRemoveLevel()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), TechTreeUnlock(), if()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneFixPBS

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), TrySetPrimaryLock(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, RoamingState(), foreach(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), WriteLog(), HomingAI()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), Hostile(), if()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, while(), Find()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), DoConstruct(), CreateBeam()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, IEntityServices, Perpetuum.EntityFramework

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), SensorJammerEventArgs(), if()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, CheckDeploymentAndThrow(), MobileWorldTeleport(), if()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), if(), BuildInsert()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), if(), RebuildAvailableFields()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), while(), FlockRepository()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), LoadAsync(), Perpetuum.AdminTool.ViewModels

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), if(), RobotTemplate()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler(), Equals()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), OnUnitVisibilityUpdated(), if()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), PerpetuumException(), if()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), Visit(), ProductionComponentCollector()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), Perpetuum.Services.ExtensionService, if()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), CreateItem(), return()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, ToDictionary(), CorporationDescription, Perpetuum.Groups.Corporations

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), WriteLog(), RetreatCombatDroneAI()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), ItemInfo(), if()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), if(), PerpetuumException()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Perpetuum.Comparers, Equals()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), SensorDampenerModule(), if()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), if(), ModuleProperty()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), CreateMessageToClient(), using()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), GenxyString(), Equals()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), TimeRange(), if()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), PersistentArtifactGenerator(), ArtifactSpawnRate()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), Perpetuum.Zones.Locking, VisitTerrainLock()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), if(), Add()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, if(), while(), Clear()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), New(), SessionID()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), OnPropertyChanged(), if()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, if(), CalculateValue()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), if(), catch()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), if(), MineralScanResultBuilder()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), if(), HybridRobotBuilder()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), NewRobotRepository(), while()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), foreach(), if()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), GetOrAdd(), if()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), foreach(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CanDeploy(), CreateDeployableItem()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), TerraformableAltitude(), BarrierInfo()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), foreach(), ReprocessSessionMember()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, ProductionDescription(), foreach(), if()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), if(), OnDebugLOS()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), SparkRepository(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), if(), PackageItemPickItem()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), ForceGrowWall(), WallBuilderModule()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), AddItemTradeInfo(), TradeItem()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), CreateUniversalCoin(), Coin()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), if(), foreach()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, Generate(), MissionStructureNameGenerator

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): SeasonStatisticsViewModel.cs, Refresh(), foreach()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): RelayState.cs, RelayState.cs, Perpetuum.Services.Relay

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2370 - "Entity (Community 2370)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2373 - "Entity (Community 2373)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2380 - "Entity (Community 2380)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneType.cs, ZoneType.cs

### Community 2379 - "Entity (Community 2379)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2376 - "Entity (Community 2376)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2336 - "Entity (Community 2336)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2334 - "Entity (Community 2334)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2326 - "Entity (Community 2326)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2325 - "Entity (Community 2325)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2329 - "Entity (Community 2329)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2330 - "Entity (Community 2330)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Log, LogType.cs

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2339 - "Entity (Community 2339)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, Open.Nat.Utils, WellKnownConstants.cs

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, Open.Nat.Enums, ProtocolType.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): SapState.cs, Perpetuum.Services.EventServices.EventMessages, SapState.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessLevel.cs, AccessLevel.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountTransactionType.cs, AccountTransactionType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2354 - "Entity (Community 2354)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2347 - "Entity (Community 2347)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2351 - "Entity (Community 2351)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2353 - "Entity (Community 2353)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2340 - "Entity (Community 2340)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2305 - "Entity (Community 2305)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2401 - "Entity (Community 2401)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2396 - "Entity (Community 2396)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.67
Nodes (3): MarketBuyItem.cs, MarketBuyItem(), if()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2386 - "Entity (Community 2386)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.67
Nodes (3): EntitiesViewModel.cs, if(), ReloadAsync()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2392 - "Entity (Community 2392)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2394 - "Entity (Community 2394)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2387 - "Entity (Community 2387)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2398 - "Entity (Community 2398)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2355 - "Entity (Community 2355)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2359 - "Entity (Community 2359)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2358 - "Entity (Community 2358)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2365 - "Entity (Community 2365)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2361 - "Entity (Community 2361)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2312 - "Entity (Community 2312)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2322 - "Entity (Community 2322)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2408 - "Entity (Community 2408)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2409 - "Entity (Community 2409)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2407 - "Entity (Community 2407)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2406 - "Entity (Community 2406)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2404 - "Entity (Community 2404)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2402 - "Entity (Community 2402)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): GangRole.cs, Perpetuum.Groups.Gangs, GangRole.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

