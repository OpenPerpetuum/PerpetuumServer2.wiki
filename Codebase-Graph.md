# Graph Report - src  (2026-08-13)

## Summary
- 20469 nodes · 34564 edges · 2700 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ILootItemRepository` - 3 edges
2. `RelocateItems` - 3 edges
3. `UnpackItems` - 3 edges
4. `UnstackAmount` - 3 edges
5. `RemoveModule` - 3 edges
6. `LootItemRepository` - 3 edges
7. `ListContainer` - 3 edges
8. `TrashItems` - 3 edges
9. `IWeatherService` - 3 edges
10. `IEntityServices` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ZoneRestoreOriginalGamma(), ZoneRemoveObjectByEid(), GiveItem(), GetWeather(), ZoneAddBlockingToLockedTiles(), UnSecure(), TestMissions() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, Visit(), using(), Update(), ActualMassProperty(), AcceptVisitor(), SigRadiusToExplosionRadius() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteTargetOrder(), WriteAllTargetsToSql(), WriteSuccessLogAllTargets(), OnMissionExpired(), LoadParticipantsFromDb(), OnMissionAbort(), Factory() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, HasTechTreeBonus(), GetZone(), GetWalletWithAccessCheck(), GetCurrentZoneConfiguration(), GetCharactersDockedInBase(), GetEid(), GetDefaultExtensions() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, EnlistTransaction(), CreateCombatLogger(), EnableSelfTeleport(), WriteFQLog(), TeleportToPositionAsync(), SetStrongholdDespawn(), OnCellChanged() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, SpawnItemRandomTarget(), SetTargetPosition_RandomTarget(), ResolveMissionStructureLocations(), ResolveLocation(), MassproduceRandomTarget(), LookUpSecondaryDefinitionOrSelectItem() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, Exists(), CorporationLoggerFactory(), GetEidByName(), GetCorporationHistory(), GetCorporationEidAndRoleFromSql(), GetInfoDictionaryForMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, SetPinCode(), SetEnterBeamType(), SetOwner(), GetLootItems(), GetLooters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, PopNpcEventInfo(), PerpetuumException(), GetCurrentProgress(), foreach(), GetArtifactType(), OnTargetComplete() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadDoubleBytes(), ReadDictionary(), ParseValueAsArray(), ParsePosition(), parser(), while() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetEPData(), GetEpBonusFromSubscription(), GetEpBonusFromEvent(), GetBoostedExtensionPoints(), FreeLockedEp(), GetActiveCharactersCount() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandlePutLoot(), HandlePing(), HandleEnablePvp(), HandleControlCommand(), HandleDeployItem(), LogoutPlayer(), lock() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, PopNpcRandomTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, MassproduceRandomTarget(), MassproduceMissionTarget(), LootRandomTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, return(), ResearchItem(), PrototypeQuery(), ProcessProductions(), StartCalibrationProgramForge(), select(), Refine() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, SelectRandomMissionStructure(), SearchForPossibleSpots(), Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetInProgressFactory(), LookUpSecondaryDefinitionOrSelectItem(), foreach(), CreateTargetInProgress() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, DoResearchKitMerge(), CreateWithRandomEID(), PBSReprocessorFacility(), PBSResearchLabFacility(), PBSResearchKitForgeFacility(), GetReserchKitMergePrice() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, CreatePBSDockingBase(), CheckWallPlantingAndThrow(), CollectFacilityNodeLevelFromInComingConnections(), IsExpiringBaseOrEgg(), IsAnyBlockingInRangeWithBeams(), IsBaseOrEgg(), HandleNodeDead() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, Update(), Stop(), TryGetInvite(), AddInvite(), ContainsInvite(), CorporateInvites (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): Outpost.cs, OnEffectChanged(), IntrusionEvent(), IsDockingAllowed(), IntrusionLogEvent, GetDockingRightsLog(), CheckIntrusionStartTime(), ClearSiteMessage() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, ModifyReinforceEnd(), LogWrite(), IReinforceState, Init(), OnUpdate(), OnUnitDamageTaken() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ScanMineral(), AdvanceTarget_ScanContainer(), AdvanceTarget_Research(), AdvanceTarget_ReachPosition(), AdvanceTarget_Teleport(), AdvanceTarget_SubmitItem(), AdvanceTarget_SummonNPCEgg() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetTargetById(), GetStandingChanges(), GetStartItems(), GetLocation(), GetIssuerById(), GetGeoscanDocumentByMineral(), GetExtensionSelectorByCategory() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_spawn_item(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_scan_container(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_loot_definition() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, PrepareItemForSale(), PerpetuumException(), Perpetuum.Services.MarketEngine, Visit(), ToDictionary(), StoreTax(), SetTax() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnInsertToDb(), OnDockingBaseDeployed(), OnEnterZone(), GetBandwithLoad(), GenerateTerritoryDictionary(), foreach() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, Vector2(), ToVector2(), ToVector3(), GetHashCode(), GetEightNeighbours(), GetAngle(), Perpetuum.Zones (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, AmmoUnloadState(), ActiveState(), AmmoHandlerState(), AmmoLoadState(), Finish(), Enter() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, return(), ResetTargetDictionaries(), ResolveLinksOnAllTargets(), OnMissionFailure(), InitStaticInfos(), MissionInProgress(), SumRewardsFromTargets() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, ToDictionary(), Perpetuum.Robots, Robot(), IsDetected(), InitLockHander(), InitProperties(), FindModuleByCategoryFlag() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Start(), using(), OnCharacterSelected(), ISession, OnCharacterDeselected(), SignOut() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, RemoveAllConnections(), PBSConnectionValidator(), ReadConnectionsFromSql(), Perpetuum.Zones.PBS.Connections, PBSConnectionHandler(), MakeConnection() (+25 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, CopyMyPrimaryDefinitionToTarget(), AcceptVisitor(), AddParametersToArchive(), Perpetuum.Services.MissionEngine.MissionTargets, ModifyWithRecord(), MissionTarget(), MissionTargetInProgressFactory() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, Translate(), SendObjectiveCompleteMail(), SendTierUnlockMail(), SendFinalStandingsMail(), SelectDailyPool(), SendActivationMailToOnlineCharacters() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, DrawMissionTargetsOnGraphics(), DrawMissionTargetLog(), DrawLayers(), DrawMissionByLevels(), CreateWallMap(), CreateWallPossibleMap(), CreateWallPlaces() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, TryMarkIntroMailSent(), season_tier_claims(), SetSeasonActive(), Perpetuum.Services.Seasons, AddActivityRate(), InvalidOperationException(), MarkLeaderboardDelivered() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, switch(), ShouldFlee(), Position(), ProcessIndustrialTarget(), SetGroup(), CanAddThreatTo(), GetLockByPosition() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, IncrementUsage(), IDespawningPortal, IConfigurablePortal, if(), Deploy(), DespawningTargettedPortal() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicContainer(), GetMarketOrThrow(), GetOwnerRefundMultiplier(), GetProductionFacilities(), GetMarket(), GetItemShop() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, ToString(), SetRunningProductionId(), ToDictionary(), GetCalibrationTemplateDefinition(), DeleteById(), ExtractCalibrationProgram(), Factory() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateFinalTimeMultiplier(), CalculateFinalProductionTimeSeconds(), CalculateFinalMaterialMultiplier(), EndProduction(), DeleteLine(), DecalibrateLine(), Mill (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, ProductionStabilityGain(), Outpost(), ProcessStabilityChange(), InformAllPlayers(), InformPlayersOnZone(), if(), RefreshEffectBonus() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, Skip(), ReadUShort(), ReadToEnd(), ReadUtf8String(), ReadString(), ReadInt(), ReadLong() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, ToDictionary(), RefreshInfo(), SendMessageToProductionEngineOnConnection(), SetProductionFacilityNodeHelper(), GetConnectedDockingBase(), DisableFacility() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetStandingPoints(), GetSlotExtensionBonus(), GetStandingOfOwnerToCharacter(), GetShortenedProductionTime(), GetFacilityInfo(), GetFacilityBonus(), EndProduction() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, SubmitTransportAssignment(), Perpetuum.Services.MissionEngine.TransportAssignments, RetrieveTransportAssignment(), PerpetuumException(), TryDeliverPossibleTransportAssignments(), TransportAssignmentHistory(), WHERE() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetLowestSellOrder(), GetHighestBuyOrder(), GetExpiredOrders(), UpdateQuantity(), values(), Update() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, HarvestPlantMissionTarget(), FetchItemMissionTarget(), FindArtifactMissionTarget(), ScanMineralMissionTarget(), ResearchMissionTarget(), ScanContainerMissionTarget() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetSecondaryLocks(), GetPrimaryLock(), GetLockByUnit(), ProcessNewLocks(), Perpetuum.Zones.Locking, OnLockStateChanged() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleLogout(), HandleClosingSocket(), HandleClientUpdate(), SendPacket(), Update(), SendStartLogoutPacket(), catch() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, catch(), AddToFinishedMissions(), AdvanceBonusInGang(), StartAsync(), SendRunningMissionListAsync(), ProcessTargetAdvancementLocked() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, GetThis(), GetProximityCheckInterval(), GetProximityBoard(), OnDead(), IsRegistered(), Init(), ICharactersRegistered (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, StartVote(), Transfer(), DeleteVote(), CastVote(), Create(), catch(), SetVoteTopic() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, ICoreAcceptHandler, GetBandwidthUsage(), ForceDailyOffset(), GetReinforceDetails(), IsFullyConstructed(), IPBSObject (+19 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinList(), GetBulletinEntries(), foreach(), GetBulletin(), PerpetuumException(), InsertEntry() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Container.cs, IsLogging(), GetItemByDefinition(), GetItemOrThrow(), PerpetuumException(), Perpetuum.Containers, OnDeleteFromDb(), OnSaveToDb() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Character.cs, GetPlayerRobotFromZone(), GetExtensions(), GetExtensionsBonusSummary(), SetExtension(), LogTransaction(), PerpetuumException(), RemoveAccountIdFromCache() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Zone.cs, ProcessUpdatedUnits(), RemoveUnit(), profiler(), GetSessionByCharacter(), GetUnit(), LoadUnits(), Update() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, CorporationDocumentViewer, CheckRegisteredAccess(), CheckOwnerAccess(), CashInCreditForDocument(), UnRegisterCharacterFromDocument(), RemoveFromAllDocuments() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, CreateDoubleConverter(), ConvertStringArray(), ConvertULong(), ConvertString(), ConvertLongArray(), ConvertIntList(), ConvertGenxyString() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CancelProduction(), CalculatePrototypePrice(), CalculatePrototypeTimeSeconds(), CalculateMaterialMultiplier(), foreach(), EndPrototype() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, UnBan(), while(), SetTopic(), SetMemberRole(), SetPassword(), SessionOnCharacterDeselected(), Perpetuum.Services.Channels (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetDefinitionAsPlantMineralFromPool(), SetDefinitionAsMineralFromPool(), SetDefinitionAsNpcFromPool(), ProcessMyQuantity(), LookUpSecondaryDefinition(), PerpetuumException(), CopyZoneInfo() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, cast(), Factory(), GetByCharacter(), CreateProductionInProgressFromRecord(), SendProductionEventToCorporationMembersOnCommitted(), PerpetuumException(), return() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, BuildSeasonScript(), AddObjectiveRow(), AddTierRow(), ApplyTimeText(), Back(), RawSqlChange(), RemoveLeaderboardRow() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, PublishMessage(), OnRespawn(), OnSafeDespawn(), Perpetuum.Zones.NpcSystem, OnDeath(), AnnouceRespawn() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, GetFullTree(), ClearChildren(), AddManyChild(), EnlistTransaction(), OnDeleteFromDb(), LoadParentEntity(), OnCommitedTransaction() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, IntrusionCorporationScore(), IncrementPlayerScore(), IncrementScore(), GetWinnerCorporationEid(), IncrementNpcScore(), GetPlayerTopScores(), GetPlayerScore() (+17 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, AddObjective(), CanExport(), AddTier(), AddLeaderboardReward(), OnIsExportingChanged(), ExportAsync(), LoadAsync() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IsValidAttackPosition(), if(), IsLockValidTarget(), IndustrialAI(), BuildPath(), foreach() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, ToDictionary(), SaveHelpersToDb(), OnUpdate(), Perpetuum.Zones.PBS, OnUpdateToDb(), GetDebugInfo() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, GetMissionInProgressCollector(), GetRunningMissionsInfo(), GetOrAddMissionBonus(), GetMissionCountData(), Initialize(), MissionBonus(), Perpetuum.Services.MissionEngine.AdministratorObjects (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Start(), ScanZone(), SetSpeedHigh(), SetSpeedLow(), while(), Update() (+16 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, while(), CheckConditionsAroundPosition(), AccuracyInfo, ArgumentOutOfRangeException(), for(), DrawEllipseOnPoint() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, TryGetLinkedTargetOrder(), TryGetLinkedTargetOrderForContainer(), while(), Update(), SignalParticipationByLocking(), ResetMissionHandler(), Perpetuum.Services.MissionEngine (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SetSpawnDelay(), OnSpawned(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, OnExit(), OnEnter() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, VisitLock(), using(), UpdateProperty(), VisitTerrainLock(), DoAction(), CheckAccuracy() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, GetPrimaryOrMostHatedHostile(), foreach(), GetPrimaryHostile(), FindNewAttackPositionAsync(), WriteLog(), UpdateHostile(), SetPrimaryDwellTime() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetAllChannels(), DeleteChannel(), Announcement(), CreateChannel(), GetPublicChannels(), GetChannelNameByDiscordId() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, cast(), if(), GetVoteEntries(), GetVotesByGroup(), GetVote(), ToDictionary() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, CanChangeModule(), AddChild(), AcceptVisitor(), MakeSlotFree(), RobotComponent(), Perpetuum.Robots, IsValidSlotTo() (+15 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetAllDefaultMarketsEids(), catch(), foreach(), GetWorldAveragePriceByTrades(), HandleGetWorldAveragePriceByTrades(), HandleInsertAveragePrice() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, switch(), SubscribeLayerUpdatedEvents(), TerrainUpdateMonitor(), TerrainUpdateInfo(), CreateUpdatePacket(), AddUpdateInfo() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OnUpdated(), SetValue(), Update(), if(), GetValue() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, GetTargetUnits(), GetDebugInfo(), foreach(), CreateWarmUpEnergyState(), PostCoreSubtract(), OnWarmUpCycle(), PBSEffectNode() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, UpdateAllProperties(), UpdateRelatedProperties(), Unequip(), switch(), SendAmmoUpdatePacketToPlayer(), ToDictionary(), InitState() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, CheckProductions(), AddToRunningProductions(), CancelProduction(), catch(), EndProductions(), ForceEndProduction(), GetFacility() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), EndProduction(), CalculateNominalResearchTimeSeconds(), CancelProduction(), CreateWithRandomEID(), ResearchQuery(), RealMaxSlotsPerCharacter() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, ToDictionary(), TryFindContainerRoot(), using(), OnInsertToDb(), Create(), GetHangarStorage(), GetCorporation() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): Player.cs, SaveCombatLog(), SendError(), SetCombatState(), switch(), using(), UpdateVisibility(), UpdateCombat() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, foreach(), CheckInsuranceOnDeath(), CleanUpOnCorporationLeave(), CountInsurances(), CleanUpInsurances(), IsPrivateInsured(), IsItemInsuredByCharacter() (+14 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, PutPlant(), GetRandomIslandPosition(), Perpetuum.Zones.Terrains, GetRandomPassablePosition(), action(), ForEachAll(), BuildLayerUpdatePacket() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetLockedEpByAccount(), GetEpForActivityHistory(), GetActiveCharactersCount(), GetEPData(), InsertExtensionRemoveLog(), IAccountManager (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, Perpetuum.Zones.PBS, IEnergyState, IEnergyStateFactory, Init(), ICoreUseHandler, CreateWarmUpEnergyState(), Exit() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): Item.cs, ComputeHeight(), BuildPropertiesDictionary(), AddProperty(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), Initialize(), GetOrThrow(), GetChangedProperties() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetTransferEfficiency(), GetCycleTimeMs(), GetMiniDebugInfo(), GetItemWorkRangeOrDefault(), KillAll(), IsCoreFull(), IsPlayer() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, CommitAsync(), ApplyPendingTranslationKeys(), ClearChanges(), AutoMarketRepository(), Perpetuum.AdminTool.ViewModels, OpenSettings(), OnCurrentModeChanged() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddPackagesMergeAsync(), AddLeaderboardRewardsAsync(), AddPackageItemsMergeAsync(), AddObjectivesAsync(), var(), if() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, DropLootToZone(), ConstructionLevelChange(), AddToDictionary(), using(), RemoveFromZone(), PBSObjectHelper(), Perpetuum.Zones.PBS (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, CheckBonusExpire(), CacheRunningMissions(), AdministrateNewMission(), catch(), UpdateExpiredMissions(), UpdateExpiredBonus(), using() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, switch(), SetTriggeredMissions(), InitPossibleMinerals(), PerpetuumException(), InitMissionResolveInfos(), MissionDataCache(), foreach() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_RandomMissionTarget(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickCategoryLeg_Click(), PickCategoryInventory_Click(), PickCategoryMain_Click(), PickCategoryChassis_Click(), PickCalibrationAttribute_Click() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, ToDictionary(), switch(), CreateNotificationMessage(), Equals(), IsOnline(), foreach(), CheckPasswordAndThrowIfMismatch() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetPrimaryLock(), GetLockByUnit(), GetLocks(), GetLockPackets(), Perpetuum.Robots, InitLockHander() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GiveUpAssignment(), GetContainer(), GiveToVolunteer(), Expired(), PerpetuumException(), PayCollateralToPrincipal(), Perpetuum.Services.MissionEngine.TransportAssignments (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, FindNewAttackPosition(), foreach(), FindNewAttackPositionAsync(), GetPrimaryUnitLock(), Enter(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), TryCollectCoreConsumption(), ToDictionary(), ModifyConstructionLevel(), HandlePBSEvent(), GetDebugInfo(), LockHostile() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, FindMissionOwnerByGuid(), catch(), FindIndustrialMissionGuidWithConditions(), Exception(), InsertDynamicArtifacts(), GenerateMissionAtLocationReport(), Init() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToCharacter(), SendToAccount(), SendToAll(), SendByCorporationRole(), ProcessMessageQueue(), MessageInfo (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckZoneForDeployment(), CheckRangeToOtherBases(), WritePBSLog(), for(), DoTerraformProtectionForEgg(), CollectConditions(), DropLootToZoneFromBaseItems() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendPacketToLooters(), PinCodePacketBuilder(), SendLootListToLooters(), PutLoots(), HasAccess() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), Commit(), DamageWallOnTile(), CubeAction(), Clone(), CheckKillDistance(), action() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, BandwidthHandler(), AddDebugInfoToDictionary(), while(), Update(), ReleaseRemoteChannel(), UseRemoteChannel() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CanKick(), CanInvite(), GetGangData(), Factory(), CompareGang(), Gang() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, DeletePortMapAsync(), catch(), CreatePortMapAsync(), ToString(), Open.Nat.Upnp, RegisterMapping() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): Mission.cs, Filter(), CheckPeriodicMissions(), CollectMyTargets(), CheckRequiredStandingsToOtherAlliances(), GetPossibleSuccessorMissionIds(), GenerateMyDictionary(), GetMissionAverageSeconds() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, ISteamManager, GetSteamIdAsString(), if(), HasSteamApp(), SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_BDecryptTicket() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, using(), Perpetuum.Modules, UpdateProperty(), switch(), if(), GenerateHeat() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CheckBuyOrderCounts(), CashInMarketFee(), CashIn(), RemoveItemsByCategoryFlags(), RemoveAll(), Perpetuum.Services.MarketEngine (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, IsGoodHighwayTarget(), OnConnectionCreated(), OnDead(), OnConnectionDeleted(), Perpetuum.Zones.PBS.HighwayNode, OnOnlineStatusChanged(), PBSActiveObjectAction() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, UnpackMany(), SendErrorMessageToOwner(), Unpack(), StackMany(), Perpetuum.Items, Initialize() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, GetPlayer(), OnCompleted(), HandleRequest(), DoChange() (+11 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, CanHandleMissionEvent(), AttachToNpc(), AddToDictionary(), AddDirectPresenceToPosition(), OnTargetComplete(), Log(), IZoneMissionTarget (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithOk(), ToClient(), WithException(), ToOnlineCharacters(), WithEmpty(), Build(), WrapToResult() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, VarName(), Perpetuum.AdminTool.Export, if(), foreach(), AddItemResearchLevelsAsync(), AddTechTreeNodePricesAsync() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnStrategy(), Update(), UnitDespawnHelper(), Cancel(), ApplyDespawnEffect(), UnitDespawnerCanApplyEffect() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, UpdatePlayerState(), using(), transaction(), SendMessage(), Perpetuum.Services.Strongholds, SendEntryMessage() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, CanSave(), BuildRobotItems(), BuildSummary(), Cancel(), SeedTranslations(), SaveAsync(), OnCloneLegChanged() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, ToString(), Update(), UpdatePresence(), GetId(), foreach(), AddConfigs() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, PlantInfo, IsPlantOnMaximumState(), IsWallInLastFewStates(), Perpetuum.Zones.Terrains.Materials.Plants, SetPlant(), UnHealPlant() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, switch(), Perpetuum.Services.EventServices.EventProcessors, SapStateAnnouncer(), Strip(), IsUpdatable(), GetStateMessage() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, AppendAllLines(), WriteAllBytes(), ToString(), WriteAllLines(), ReadAllLines(), MoveFile() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): Npc.cs, Tag(), Perpetuum.Zones.NpcSystem, return(), ShouldFlee(), UpdateVisibility(), using(), OnDead() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, IsEmpty(), ILootItemRepository, Update(), GetAll(), DeleteAll() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, while(), ToInt(), ToFixedFloat(), unchecked(), ToBool(), RotateRight(), RotateLeft() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, Timeout(), ToDictionary(), ToString(), SaveToDb(), MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, GetWinnerCorporation(), AddParticipants(), Builder(), Build(), StabilityAffectingEvent, Perpetuum.Services.EventServices.EventMessages (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, GetNode(), CreateNode(), GetNearestNode(), for(), MineralLayer(), HasMineral(), LoadMineralNodes() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToHomeAI(), WriteLog(), Update(), ToEscortIndustrialDroneAI(), return(), ToAggressorAI() (+10 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, IEntityRepository, GetFirstLevelChildrenByOwner(), GetFirstLevelChildrenByCategoryflags(), GetName(), Delete(), GetChildByDefinition() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, foreach(), FindPath(), CompareTo(), for(), while(), ToString() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): Container.cs, ReloadItems(), GetItems(), if(), GetItem(), catch(), AddItem(), AddLogEntry() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, GetComponentAmountFromSql(), InsertProductionComponentsForRobotComponent(), LoadAllLiveFacilityEids(), InsertComponentToSql(), ProcessComponentRequirement(), LoadStorageEid(), LoadFacilityEidsFromActiveZones() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): Market.cs, SeasonActivityEvent(), return(), MarketTaxHelper(), PayOutToSeller(), RecordWeeklyRawMatPurchase(), ForceInsertAveragePrice(), BuyOrderFulfilledToCharacter() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogRandomItemCreated(), if(), LogActivation(), LogOpen(), UseLotteryItem(), using() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItemRepository, Update(), LootItem(), GetByDefinition(), IsEmpty() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, GetSpawnPosition(), AddProperty(), CloseAllChannels(), ConsumeAmmo(), CreateAndConfigureRcu(), OnAction() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, if(), Enter(), GetCoreDemand(), GetKickStartCoreRatio(), WarmUpCycleWork(), WriteLog(), ToWarmUpState() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), SnapshotFriendlyPositions(), ToHomeAI(), ToAggressorAI(), ScoreCandidate(), IsValidSupportPosition(), RunModules() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), ExportEntityAsync(), ApplySelectedCategoryToCurrentRow(), EntitiesViewModel(), CanExport(), OnIsLoadingChanged(), foreach() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetAdditiveComponent(), catch(), foreach(), GetRepairRatio(), GetMaterialExtensionBonus(), GetFacilityInfo() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitMission(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChangeCalculator(), SelectRewards(), CollectStandingChanges(), CalculateEstimation() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, CalculateSlopeByAltitude(), CalculateBufferOffset(), VisitSingleTileTerraformingOperation(), while(), VisitLevelTerraformingOperation(), tileAction(), VisitBlurTerraformingOperation() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, ContractAnnotationAttribute(), AspMvcControllerAttribute(), AspMvcAreaAttribute(), BaseTypeRequiredAttribute(), UsedImplicitlyAttribute(), PublicAPIAttribute() (+9 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Perpetuum.Services.Relics.RelicManagers, MakeRelic(), if(), RefreshBeam(), foreach(), for() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, IsRegistered(), GetRegisteredDictionary(), GetRegisteredMembers(), Delete(), CreateNewToSql(), WriteBody(), UpdateValidUntil() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, Perpetuum.Modules, GenerateHeat(), OnAction(), OnGathererMaterial(), switch(), UpdateProperty(), using() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetHomePosition(), for(), foreach(), GetBehavior(), SpawnAllMembers(), GetSpawnPosition(), OnMemberDead() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, AcceptVisitor(), SentryTurret(), UpdateVisibility(), UpdateUnitVisibility(), IsHostilePlayer(), if() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToString(), IsModifyTimeValid(), Perpetuum.Services.MarketEngine, MarketOrder(), PayBackBuyOrder(), if() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, foreach(), catch(), EjectCargo(), SetTurretType(), OnUpdate(), Save() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, RemoveFlock(), OnPresenceExpired(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, ClearFlocks(), ExpiringPresence() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, CancelAfter(), LogError(), ContainsIgnoreCase(), GetXmlElementText(), Delay(), HasFlag(), WhenAny() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, switch(), SetFindRadius(), Perpetuum.Services.MissionEngine, Save(), SetSelectableSpotAmount(), GetStaticObjectsFromZone(), GetMissionSpotsFromUnitsOnZone() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, Perpetuum.Modules, using(), while(), if(), foreach(), for() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), LootItemBuilder(), Create(), AsRepackaged(), AsDamaged() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, WriteAllLines(), AppendAllLines(), Perpetuum.IO, ReadAllLines(), MoveFile(), ReadAllBytes() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidatePlants(), SetBlockInfo(), SpawnPlants(), SetPlantInfo(), NatureCube(), GrowPlants(), KillOnDistance() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, AbortMissionByRequest(), SendRunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcPresenceExpired(), RunningMissionList(), FindMissionInProgress() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), GetActiveReinforcments(), foreach(), GetHomePos(), CheckReinforcements() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, WriteLog(), PBSEffectSupplier, Perpetuum.Zones.PBS.EffectNodes, Update(), Exit(), CollectCoreConsumption() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, VolumeWrapperContainer, ToDictionary(), OnDeleteFromDb(), GetAssignmentInfo(), IsDeleteAllowed(), GetItems(), ClearAssignmentId() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, FastRandom(), using(), return(), NextTimeSpan(), NextLong(), NextString() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, GetHashCode(), if(), foreach(), Perpetuum.Zones, SessionlessPlayerTimeout(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_lock_unit() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, DrawPassableInGreen(), DrawNpcFlocksOnGraphic(), CreateTeleportDecorMaps(), CreatePlantMap(), DrawNpcPresencesOnGraphic(), if(), RegisterCreator() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, if(), Init(), GetIntrusionLootInfos(), GetNpcLootInfos(), LoadIntrusionLootInfos(), LoadNpcLootInfosFromDb() (+8 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, InsertChunk(), if(), foreach(), Init(), while(), Perpetuum.Services.MissionEngine (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadDefinitionConfigs(), TryGet(), Perpetuum.EntityFramework, Get(), Exists(), EntityDefaultReader() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectByToken(), RemoveEffectsByType(), RemoveEffectsByCategory(), EffectPropertyUpdateHelper, Apply(), ContainsOrPending(), CanApplyEffect() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, return(), RemovePBSBase(), Perpetuum.Services.ProductionEngine, ProductionManager(), RefreshPBSFacility(), Stop() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendTarget(), AppendByte(), AppendLong(), AppendInt(), Packet(), if() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, if(), EconomyInsuranceViewModel(), CanRecalculate(), catch(), foreach(), Perpetuum.AdminTool.ViewModels (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, ZoneTerraformTest, TryDoOperationAndCheckAffectedBySlope(), while(), using(), lock(), GetSlopeFromBuffer(), HandleRequest_real() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetSparkTeleportDescriptionInfos(), SparkTeleportHelper(), Perpetuum.Services.Sparks.Teleports, DeleteAndInform(), DeleteAllSparkTeleports(), CreateSparkTeleport() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfFalse(), Perpetuum, ThrowIfError(), return(), ThrowIfNullOrEmpty() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, OnFlockAdded(), OnFlockAllMembersDead(), if(), for() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, foreach(), EntityRepository(), if(), while(), LoadStatsAsync(), Perpetuum.AdminTool.Entities (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, GetLayerTypes(), Any(), for(), return(), if(), LayerTypeFlags() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, UpdateProperty(), OnAction(), switch(), Perpetuum.Modules, OnError(), CalculateValue() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), ReloadAsync(), ResolvePresenceName(), SaveAll(), TryAddNew() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, if(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, SapAttackerSpawner(), CheckState(), CheckMessage() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteInteger(), WriteDecimal(), WriteEscapedString(), WriteFloatBytes(), Perpetuum.GenXY, writeAction(), ToString() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Save(), TryAddNew(), ValidateGenxy(), ExportTemplateAsync(), CanExport(), Discard(), OnFilterTextChanged() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, catch(), if(), InitializeComponent(), while(), Perpetuum.AdminTool.Views, RobotTemplatesView() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetSource(), Factory(), Perpetuum.Zones.Effects, SetOwnerToSource(), WithRadiusModifier(), WithToken(), WithTargetSelector() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): Gate.cs, Perpetuum.Zones.Gates, OnEnterZone(), OnRemovedFromZone(), OnDamageTaken(), Save(), ToDictionary(), UseItem() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, UpdateDefaultUnit(), ZoneUnitServiceFactory(), ZoneUnitService, GetAll(), AddUserUnit(), AddUnit() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, SetCooldownInterval(), SetDespawnTime(), ApplyTeleportCooldownEffect(), AcceptVisitor() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Perpetuum.Services.Relics, IsSpawnTooClose(), IsValidPos(), MakeRelic(), Start(), Stop(), Update() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetActiveSparkId(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark(), DeactivateSpark(), UnlockedSpark(), ResetSparks(), SendSparksList() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherService(), Subscribe(), Update(), WeatherInfo(), GetRandomWeather(), for() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetRelicInfo(), GetLifeSpan(), BuildAndAddToZone(), GetPosition(), ToDebugDictionary(), UpdatePlayerVisibility(), Perpetuum.Services.Relics (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, if(), foreach(), GetTargetsByPosition(), GetTargetUnits(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, Clamp(), AllowAscii(), AllowExtras(), RemoveSpecialCharacters(), return(), Perpetuum (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeleteTier(), BuildActivate(), BuildDeactivate(), BuildDeleteObjective(), Perpetuum.AdminTool.Seasons, BuildUpdateObjective(), BuildUpdateTier() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, switch(), UpdateState(), Strip(), for(), Abbreviate(), BuildChatAnnouncement(), BuildTopicFromState() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadEquipmentSetsAsync(), LoadActivityRatesAsync(), LoadAvgPointsPerDayAsync(), LoadAllSeasonsAsync(), LoadTierDistributionAsync(), LoadObjectiveCompletionAsync(), LoadParticipantCountAsync() (+7 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), Perpetuum.Units.FieldTerminals, OnRemovedFromZone(), ToDictionary(), SendInfoToCharacter(), GetPublicContainer() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonInfo(), SeasonAddTier(), SeasonCreate(), SeasonForceEnd(), SeasonDeactivate(), var(), SeasonStatus() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Perpetuum.Groups.Gangs, GangManager(), JoinMember(), if(), OnGangMemberRemoved(), SetRole() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick(), OnRemoveSelectedClick(), OnVmPropertyChanged(), OnAddLanguageClick(), OnAddKeyClick() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, Perpetuum.Services.Relics, GetRate(), GetRelicInfo(), if(), HasPosition(), RelicSpawnInfoReader() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingInfo(), InsertStandingLog(), InsertOrUpdate(), GetStandingLogs(), Perpetuum.Services.Standing, GetStandingForCharacter() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Insert(), GetAllChannelNamesByCharacter(), HasMembers(), GetAllByCharacter(), Get(), if() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Init(), IEscalatingFlocksReader, IEscalatingPresenceFlockSelector, if(), GetMaxLevelForPresence(), GetFlocksForPresenceLevel() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), if(), Update(), Delete(), AcceptVisitor() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), Perpetuum.PathFinders, RegisterDebugHandler(), return(), PathFinderNode(), PathFinderNodePassableHandler() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, SetPosition(), GetPosition(), GetLevel(), RelicInfo(), Perpetuum.Services.Relics, GetID() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, ReadModules(), OnChassisDefinitionChanged(), OnHeadDefinitionChanged(), Perpetuum.AdminTool.ViewModels, OnLegDefinitionChanged(), ModuleData, for() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Create(), return(), Perpetuum.Groups.Alliances, IsMember(), PrivateAlliance, LoadCorporationsFromDb() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, AddMember(), switch(), IsFreelancerCorporation(), Perpetuum.Groups.Corporations, if(), return() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, OnPresenceExpired(), IGrowingPresence, GrowingPresence(), foreach() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, RobotTemplateRelationsViewModel(), RemoveSelected(), ResolveTemplateName(), ResolveEntityName(), ReloadAsync(), OnRowPropertyChanged(), catch() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): Egg.cs, RemoveFromZone(), EndProgressBar(), Perpetuum.Zones.Eggs, OnUpdate(), Egg(), SendBeamToPlayer(), Validate() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, ListGoodiePacks(), GetGoodiePacks(), GetNonRedeemedCampaignIds(), GetMyRedeemableItems(), GetAll(), SetRedeemed(), ToDictionary() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, ReloadAsync(), RenameSet(), RemoveThreshold(), RemoveMember(), AddMember(), OnSelectedSetChanged(), DeleteSet() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnRowPropertyChanged(), catch(), OnFilterTextChanged(), NpcLootViewModel(), MatchesFilter(), TryAddNew(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, Generate(), FindStartPosition(), CreateMineralNode(), MineralNodeGeneratorBase(), IsInRangeOfBaseOrTeleports(), KeepOutDist(), IsValid() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, for(), CreateDelayState(), DynamicPoolPresence(), CreateWaveState(), CreatePortalState(), Perpetuum.Zones.NpcSystem.Presences (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), VALUES(), WITH(), while(), INSERT() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, ToHomeAI(), Update(), ToAggressorAI(), SelectScreenFriendly(), IsValidCoverPosition(), Point(), Perpetuum.Zones.NpcSystem.AI (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, RemoveCurrentEffect(), Init(), OnEffectChanged(), OnEffectRemoved(), OnApplyEffect(), WarmUpEnergyState(), SaveToDb() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectAdded(), GetEffects(), if(), foreach(), OnEnterZone(), InitCollection() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): Area.cs, FromRectangle(), ContainsInInnerCircle(), ForEachXY(), AddBorder(), Position(), ToString(), Point() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, CreateBeam(), ConsumeAmmo(), BlurTerraformingOperation(), PerpetuumException(), OnAction(), LevelTerraformingOperation() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, ModifyOptimalRange(), GetExplosionRadius(), Initialize(), GetPropertyModifier(), if(), AddProperty() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, values(), DeleteById(), DeleteAll(), CreateFromRecord(), MineralScanResultRepository(), if() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, AddMany(), Perpetuum.Services.Standing, GetReputationFor(), Init(), GetStandingsList(), GetStandingLogs(), WriteStandingLog() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetPublicCorporationHangarStorage(), GetItemShop(), GetPublicContainer(), GetProductionFacilities(), GetMarket(), foreach(), Perpetuum.Units.DockingBases (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetSourceRange(), SetDescription(), SetListable(), SetLandingSpot(), SetId(), SelectTypeByZones(), Build() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, Perpetuum.Zones.Decors, SetDecor(), SampleDecorEnvironment(), IDecorHandler, InsertDecorSql(), DeleteDecorSql() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, GetOrThrow(), ToDictionary(), if(), GetByName(), Perpetuum.EntityFramework, TryGet() (+6 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateBeam(), builderAction(), CreateBeams(), CreateDebugBeam(), CreateAlignedDebugBeam(), SendBeamsToPlayer() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, foreach(), ItemPropertyModifier(), if(), AddProperty(), AcceptVisitor(), OnStateChanged() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAll(), GetMegaCorporationEids(), GetPureCorporationFromAllianceByPostFix(), GetPureCorpsByAlliance(), IsAllianceDefault(), GetByAlliance(), GetCorporationName() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, AddProperty(), AddEffectModifier(), CalculateValue(), ConsumeAmmo(), switch(), MiningProbeAccuracy() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddBodyPullThreat(), return(), UpdatePseudoThreats(), SmartCreature(), RemovePseudoThreat(), RecalculateMaxCombatRange(), if() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, Perpetuum.AdminTool.ViewModels, RemoveItem(), SaveNewPackage(), PackagesViewModel(), NewPackage(), OnSelectedPackageChanged(), OnFilterTextChanged() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, catch(), CloseUdpClients(), AnalyseReceivedResponse(), Receive(), foreach(), RaiseDeviceFound() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, if(), LockOrUnlockZoneLayers(), CheckZoneId(), foreach(), HandleLocalRequest(), CheckRequiredArgLength(), ChatCommand() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SampleDecorEnvironment(), Initialize(), InsertDecorSql(), foreach(), Perpetuum.Zones.Decors, DeleteDecorSql(), DeleteDecor() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, CreateEntityFromRecord(), GetName(), GetFirstLevelChildrenByCategoryflags(), GetChildrenCount(), GetFirstLevelChildrenByOwner(), GetChildByDefinition(), Update() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ProcessOverheat(), switch(), RemoveAllOverheatEffects(), Perpetuum.Robots, ItemPropertyModifier(), Decrease() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllRoles(), Perpetuum.Groups.Alliances, if(), GetAllianceInfo(), IsAnyRole(), foreach() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Remove(), OnConnectionAccepted(), Perpetuum.Services.Sessions, OnSessionRsaKeyReceived(), OnSessionDisconnected(), using(), Start() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadMarketDataAsync(), LoadPriceIndexAsync(), Perpetuum.AdminTool.Economy, LoadBasketAsync(), LoadVelocityAsync(), EconomyMarketHealthRepository() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, ReceiveCallback(), switch(), StartSending(), Send(), Perpetuum.Network, OnProcessOutputPacketData(), CreatePacket() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, IsInRangeOf3D(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), GenerateSpecimenProcessingItemList(), GetItemInfo(), IncrementPlayerScore(), while() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, GetRelicInfo(), IsAlive(), IRelic, Init(), Perpetuum.Services.Relics, ToDebugDictionary() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Perpetuum.Reactive, OnSubscribe(), Unsubscribe(), Subscribe(), OnError(), if() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, SetTargetFromConfig(), LookUpTargetFromConfig(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, IsBetterThanOther(), AcceptVisitor() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, TrainingExitStrategy(), switch(), if(), foreach(), CharacterWizardInfo() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RemoveBasketItem(), RefreshAsync(), AddBasketItem(), OnIsLoadingChanged(), EconomyMarketHealthViewModel(), foreach() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, foreach(), DequeueNewUpdates(), ForceUpdateGrids(), EnqueueNewUpdates(), UpdateHolderCell(), UpdateGrid() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetZ(), FixZ(), GetPosition(), GetPassablePositionFromDb(), CreateArea(), Position() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverAsync(), NatDiscoverer, foreach(), NatDeviceNotFoundException(), if(), DiscoverDevicesAsync() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, MissionInProgressCollector, NofRunningMissions(), GetMissionsInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, IsMissionCurrentlyRunning(), RemoveMissionInProgress() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), FindPassablePointInRadius(), CheckLinearPath(), DoAoeDamageAsync(), DoAoeDamage(), Perpetuum.Zones, ILayerFileIO (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToString(), ToDictionary(), UpdateUsedComponents(), SearchForAvailableComponents(), Perpetuum.Services.ProductionEngine, ProcessComponentRequirement(), ScaleComponents() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), GetAll(), NullMineralNodeRepository, MineralNodeRepository(), using() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, CleanupAllAttackers(), catch(), CheckMessage(), CheckState(), foreach(), GetNextWave(), NpcSpawnEventHandler() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadPricingTraceAsync(), LoadNicFlowAsync(), LoadGatherBreakdownAsync(), LoadOrdersAsync(), LoadDerivedMaterialsAsync(), LoadConfigAsync(), foreach() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, SaveAll(), TryAddNew(), ResolveSpawnName(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), PresencesViewModel() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, Close(), if(), PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickCalibrationCategory_Click(), PickAttributeMain_Click() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), return(), OpenMail(), NewMassMailCount(), Perpetuum.Services.Mail, ListFolder() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Distance(), Area(), Clamp(), Contains(), SqrDistance(), if() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StartShutdown(), SendStateToAll(), SendToAll(), Shutdown(), Perpetuum.Host, HostShutDownManager() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Stop(), Perpetuum.Zones.Terrains.Materials.Minerals, ProcessLayerActions(), Start(), RunAction(), while() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckPvpState(), CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), CheckActiveModules(), while() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, BuildSummary(), nameof(), foreach(), LoadCloneAsync(), InitializeAsync(), CanSave(), SaveAsync() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): Position.cs, Point(), IsInRangeOf2D(), if(), IsWithinRangeOf2D(), GetUlongHashCode(), while(), TotalDistance2D() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsUniqueCategoryFlags(), while(), return(), Perpetuum, IsCategoryExists(), IsAny() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, SteamManager(), Init(), Perpetuum.Bootstrapper, Start(), PerpetuumBootstrapper, GetContainer(), WriteCommandsToFile() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, foreach(), DisplayMissionSpotsProcess(), Factory(), DoBeams(), CollectMissionSpots(), Update() (+5 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetExtensionByID(), GetExtensionIDByName(), Extension(), GetExtensionByName(), GetPrerequiredExtensionsOf(), GetExtensionIDsByName() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), DeleteMail(), SendWelcomeMailExitTutorial(), using(), SendWelcomeMailBeginTutorial(), MoveToFolder(), OpenMail() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), ToDictionary(), CollectMyMissions(), if(), Init(), FromRecord() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetAdditiveComponent(), Refinery, return(), RefineQuery(), GetMaterialMultiplier(), Refine() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, CreateGang(), ChangeLeader(), JoinMember(), GetGang(), IGangManager, DisbandGang() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, switch(), Update(), Point(), using(), VisitBlurTerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitTerraformingOperation() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Use(), Update(), Perpetuum.Services.MissionEngine.MissionStructures, OnUpdate(), CreateSuccessBeam(), IsInAlarmSwitchRange(), GetUseResult() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetStaticUnits(), GetBuildingsDictionaryForCharacter(), IsUnitWithCategoryInRange(), IsAnyConstructibleWithinRadius2D(), GetUnits(), GetUnitOrThrow(), GetUnitsWithinRange2D() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, CancelLogout(), Stop(), SendPacket(), ResetLogoutTimer(), SendBeam(), SendBeamIfVisible() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), PresencesView(), if(), OnShowFlocksClick(), OnAddClick(), OnReloadClick() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerCycleTime(), CreateDeployableItem(), Initialize(), HealWallsInRadius(), OnEnterZone(), IsMedicineLeft(), Kill() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, while(), switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendBitmapFinished(), SendDrawFunctionFinished(), FromRecord(), MissionTargetSuccessLogEntry (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), HandleRequest(), if(), using(), CheckCombatState() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), GetMaxRegisteredCount(), GetProbeInfo(), if(), IsAllProbesVisible(), OnDeviceDead(), OnUnitsFound() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, HandleRequest(), if(), using(), RelocateItems, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyFalloff(), if(), GetParentRobot(), ModifyCycleTime(), GetParentModule(), GetOrLoadParentEntity() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), if(), Send(), OnReceived(), SendAsync(), Perpetuum.Network (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionStandingRequirement(), MissionProgressUpdate, MissionStandingChange(), MissionReward(), MissionIssuer(), ToString() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, Perpetuum.Containers, CorporationHangarRentInfo, GetParentDockingBase(), if(), GetCorporationHangarRentInfo(), PublicCorporationHangarStorage() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByMissionLevel(), Perpetuum.Items.Templates, if(), GetRelatedTemplateOrDefault(), GetRandomDummyDecoyOthers(), GetRandomIndustrialNpc() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, PostCurrentServerInfoToWebService(), SaveServerInfoToDb(), if(), IServerInfoManager, Perpetuum.Services.Relay, Deserialize() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), DockingBaseMapVisibility(), AddToDictionary(), PBSTerritorialVisibilityHelper(), Init() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToDictionary(), GetDisplayType(), GetAsUnit(), InsertToDb(), Perpetuum.Zones.PBS.Connections, return(), ToString() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, foreach(), Delete(), if(), PauseProduction(), ProductionInProgress(), ProductionInProgressRepository(), GetAllByFacility() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), Perpetuum.Groups.Corporations, GetOrThrow(), GetLandMineEids(), GetProximityProbeEids(), GetMaximumProbeAmount() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetNextPresence(), NotImplementedException(), GetAllActivePresences(), if(), HasActivePresence(), ToString() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), Perpetuum.EntityFramework, Get(), Exists(), GetDefinitionsByCategoryFlag(), GetAll() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), IsDBNull(), Perpetuum.Data, GetValue(), RecordsToDictionary(), Contains(), DataRecordStepper() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Perpetuum.Zones.Beams, Beam(), IBeamBuilder, Build(), WithTarget(), WithBulletTime(), WithSlot() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, while(), Perpetuum.Collections.Spatial, if(), GetCell(), GetCellCoordIndex(), foreach() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, EconomySnapshotService, catch(), TakeSnapshotAsync(), Init(), Start(), Perpetuum.Services.Economy (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): Presence.cs, ToString(), Update(), ClearFlocks(), AddDebugInfoToDictionary(), RemoveFlock(), LoadFlocks(), FlockFactory() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), SetupEffect(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, if(), RemoveEffect() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): Damage.cs, Damage(), CalculatePlantDamages(), Build(), CalculateDamages(), foreach(), DamageBuilder, IDamageBuilder (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), ToString(), CompareTo(), CalculateCost(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), for() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, if(), HandleRequest(), UnstackAmount, using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, if(), Contains(), foreach(), IndustrialValueManager, GetMostValuableTarget(), ToDebugString() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, foreach(), CreateValidator(), ValidateSelectedPoints(), TwoPointIslandValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, if() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Update(), QueueItem, GetQueueInfoDictionary(), ProcessQueueAsync(), ProcessQueue(), Perpetuum.Zones, Factory() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), GetVisibility(), GetUnitsWithinRange2D(), foreach(), Perpetuum.Units, IsDetected(), IsInRangeOf3D() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTotalNicAsync(), LoadIdleNicAsync(), LoadSnapshotsAsync(), LoadTop10Async(), LoadTop10CorpAsync(), LoadAsync() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), UpdateUnitVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, OnAggression(), OnUpdate(), HasCommandBotPrimaryLock() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), OnUpdate(), GetLevelIncrease(), IsContributing(), OnEnterZone(), GetDebugInfo(), CreateActiveEnergyState() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), Stop(), return(), InitRelayManager(), ReleaseAllUpnp(), Map(), InitGame() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, for(), GetAllMappingsAsync(), ReleaseAll(), GetSpecificMappingAsync(), RegisterMapping(), if(), Open.Nat (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), Perpetuum.Zones, NullZoneSession, ResetLogoutTimer(), SendBeam(), EnqueueLayerUpdates() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), BuildInsertSet(), BuildRenameSet(), Perpetuum.AdminTool.EquipmentSets, BuildUpsertThreshold(), BuildDeleteSet() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, IN(), ICustomRiftConfigReader, GetPosition(), IsExcluded(), Perpetuum.Services.RiftSystem, GetDestinations(), foreach() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, AppendToPacket(), AddToDictionary(), ToDictionary(), Perpetuum.Items, ItemProperty(), IsRelated(), ToDebugString() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckActiveModules(), if(), CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), HandleRequest() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToCharacter(), SendByCorporationRole(), Perpetuum, SendToAll(), SendToAccount(), SendToOnlineCharacters() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, Unit, UnitStates(), SetFlag(), if(), OnArmorChanged(), return() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, using(), PerpetuumException(), GetConstructionRadius(), catch(), CheckDefinitionRelatedConditionsOrThrow(), Perpetuum.Zones.PBS, OnEnterZone() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, Perpetuum.Zones.Terrains.Materials.Minerals, IMineralConfigurationReader, MineralConfiguration, MineralConfigurationReader, IMineralConfiguration, ToString() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, FloodFill(), DirectionTo(), Distance(), return(), IsInRange(), Perpetuum, OffsetInDirection() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), OnStateChanged(), Perpetuum.StateMachines, Pop(), Push(), StackFSM (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, CorporateHangarFolder, AcceptVisitor(), AddItem(), if(), OnLoadFromDb(), Perpetuum.Groups.Corporations (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SetSpawnDelay(), IsValidSpawnPosition(), NextWaveReady(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, RunTask(), FindSpawnPosition() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddItemInfo(), AddEntityInfo(), Visit(), Perpetuum.RequestHandlers, catch(), Build() (+4 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToDictionary(), Perpetuum.Services.MissionEngine.MissionStructures, Init(), Insert(), GetIssuerCorporationByCategory(), FromRecord(), switch() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), SampleEnvironment(), Position(), Tile, ToDictionary(), CollectEnvironmentData(), FromDictionary() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Deploy(), CountNonDiagonalPlants(), catch(), while(), return(), Perpetuum.Zones.PlantTools, GetTargetPlantType() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), Perpetuum.Services.Relics, GetZoneConfig(), GetTimeSpan(), GetZoneRelicConfiguration(), GetMax() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, GetMemberRole(), CanPayOut(), AddMember(), CancelAllCorporationOrders(), CanTransfer(), PrivateCorporation(), PerpetuumException() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), GetStandingsList(), ReloadStandingForCharacter(), SetStanding(), Perpetuum.Services.Standing, IStandingHandler (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ShouldStopFleeing(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), ToAggressorAI(), Enter(), ComputeRetreatDistance() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ModulesFromDictionary(), OnBuild(), OnValidate(), Perpetuum.Items.Templates, RobotTemplateFactory(), CreateFromDictionary(), BuildComponents() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): Module.cs, ToDictionary(), UpdateProperty(), SimulateRobotPropertyModifiers(), Unequip(), Perpetuum.Modules, ParentIsPlayer(), GetPropertyModifier() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), Update(), CalculateValue(), Perpetuum.Zones.Blobs, if(), BlobHandler() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), while(), Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), LoadActivePlayerCountAsync(), EconomySinkRepository() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, if(), foreach(), EffectHandler(), ContainsToken(), ContainsEffect(), RemoveEffects(), while() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, foreach(), CalculateHashCode(), Update(), Perpetuum.Data, InsertAndGetIdentity(), ToDictionary() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), ZoneRiftConfigRepository(), ZoneRiftConfig(), GetMaxLevel(), GetZoneConfig(), Perpetuum.Services.RiftSystem (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Get(), Delete(), DeleteMember(), UpdateLeader(), Perpetuum.Groups.Gangs, Insert(), Update() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, SetRole(), Perpetuum.Groups.Corporations, HasAllRoles(), GetHighestContainerAccess(), HasRole(), ClearRole(), GetRelatedRemoveAccess() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, DoSiegeCorporationSharePayOut(), AddOwnerIncome(), catch(), using(), IntrusionHelper, GetMySitesLog() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, return(), if(), PerpetuumException(), PlantHarvester(), HarvestPlant() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, GetTeleportDescriptions(), GetSourceList(), AcceptVisitor(), if(), OnEnterZone(), TeleportColumn() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, if(), BuildStatChanges(), ComputeDeleteChanges(), foreach(), ComputeChanges(), BuildInsertEntityWithStats() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ContainerScannerModule, foreach(), if(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), ContainerScanner() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Perpetuum.Threading.Process, CompositeProcess(), AddProcess(), foreach(), AnonymousProcess(), Update() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetAll(), foreach(), CharacterExtensionCollection(), SelectById(), if(), GetLevel() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), TryCollectCoreConsumption(), PostCoreSubtract(), GetDebugInfo(), OnEnterZone(), Perpetuum.Zones.PBS.ArmorRepairers, OnUpdate() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), OnSummonSuccess(), Update(), foreach(), Summoner(), if(), Enter() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, HighwaySegmentInfo, Factory(), GetLiveHighwaySegments(), BoundingArea(), IsPointWithinRange(), Perpetuum.Zones.PBS, Start() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, ReturnToHomePosition(), GatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, if(), UpdateIndustrialTarget(), Update() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, LoadFromClone(), UpdateCategory(), RemoveComponent(), AddComponent(), if() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), ToString(), ResetToDefaultValue(), Perpetuum.Items, Multiply(), AddToDictionary(), Add() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, Area(), FromXY(), Perpetuum.Collections.Spatial, IsNeighbouring(), GetNeighbours(), GetHashCode(), while() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), OnSaveClick(), OnTestClick(), OnCancelClick(), Perpetuum.AdminTool.Views, ConnectionSettingsWindow() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), foreach(), BuildInsertPackageItem(), BuildInsertPackage(), BuildUpdatePackage(), BuildInsertPackageWithItems() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsyncProcess(), AsTimed(), ToCompositeProcess(), ToAsync(), Perpetuum.Threading.Process, TimedProcess() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, if(), Add(), Get(), GetUpdatedProperties(), GetEnumerator(), OptionalPropertyCollection (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Save(), Update(), Perpetuum.Zones.CombatLogs, Log(), Expired(), catch() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, TryGetMaxHomeRange(), foreach(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), FindNextRoamingPosition(), CompareTo() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, AddProperty(), ActiveModule(), GetLineOfSight(), if(), IsInRange(), HandleOffensivePVPCheck(), ModifyValueByOptimalRange() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Perpetuum.Services.Looting, SplittableLootGenerator(), if(), foreach(), Generate(), GetGenerators() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetDockingBase(), foreach(), CheckFacilitySlots(), CreateSystemStorage(), OnRemoveFromGame(), GetStorage(), if() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, IsHostilePlayer(), AddThreat(), SetCommandRobot(), Scoop(), Perpetuum.Zones.RemoteControl, RemoteChannelDeactivated(), RemoveFromZone() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, switch(), UpnpNatDeviceInfo(), Open.Nat.Upnp, IsValidClient(), IsValidControllerService(), lock(), for() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, return(), if(), Perpetuum, FromDbDataRecord(), Extension(), GetHashCode() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), if(), foreach(), SerializeObject(), ConvertLong(), ConvertInt(), ConvertEnumerableStringObject() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IChannelMemberRepository, GetAllByCharacter(), Get(), HasMembers(), Delete(), Perpetuum.Services.Channels (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, IStandingRepository, InsertOrUpdate(), GetStandingLogs(), InsertStandingLog(), GetStandingForCharacter(), DeleteNeutralStandings() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), while(), OnRemoveClick(), OnAddClick(), FlocksView() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), ToDictionary(), Perpetuum.Log, LogEventBase(), Perpetuum.Services.TechTree (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, ChannelLoggerFactory(), ChannelLogger(), MemberLeft(), IChannelLogger, if(), MemberJoin() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnFlockRemoved(), Presence(), OnUpdate(), OnFlockAdded(), if(), AddFlock(), foreach() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToString(), ToDictionary(), Perpetuum.EntityFramework, GetHashCode(), Equals(), if() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, PerpetuumServerService2(), catch(), ExecuteAsync(), if(), Perpetuum.ServerService2, while() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Perpetuum.Services.Insurance, InsurancePriceRefreshService, if(), catch(), RefreshAsync(), Update() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), Subscribe(), OnSubscribe(), Clear(), BeamService(), foreach() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TryInvokeStrategy(), TargetPropagatedPrimary(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetMostHatedOrClosest(), TargetClosest(), CombatTargetSelectionStrategy() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetAll(), GetAccessLevel(), GetBySteamId(), Delete(), Insert(), PerpetuumException(), return() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), MakeRelic(), RefreshBeam(), OutpostRelicManager(), Perpetuum.Services.Relics, for() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), OnDiscardClick(), OnAddStatClick(), OnDeleteEntityClick(), OnPickCategoryClick(), Perpetuum.AdminTool.Views, while() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ProgressCounter(), HandleMissionEvent(), if(), foreach(), OnHandleMissionEvent(), ToString(), ZoneMissionTarget() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, if(), foreach(), AddProcess(), Stop(), RemoveFirstProcess(), RemoveProcess() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): SAP.cs, ExtendTimerOnce(), AppendTopScoresToPacket(), BroadcastSAPInfoPacket(), using(), SendSAPPlayerInfoPacketToPlayer(), OnTakeOver(), SAPPlayerInfo() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnAction(), if(), AddProperty(), NoxModule(), ConsumePlasma(), SetupEffect() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, foreach(), Clear(), Contains(), ToDebugString(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpNatDevice(), foreach(), if(), IsSearchAddress(), Open.Nat.Pmp, CreateSocketsAndAddGateways() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, WriteReportByType(), switch(), if(), foreach(), DrawEllipseOnPoint() (+3 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), IRepository, Get(), GetAll(), Insert(), IReadOnlyRepository (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, if(), CreateUpdateProfiler(), action(), for(), ExecutionTimeOf(), return() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName(), HandleRequest(), using(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, if(), HandleRequest(), foreach(), ZoneSectorList(), Perpetuum.RequestHandlers, ZoneSector (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonPackageItem, SeasonActivityRate, SeasonCharacterPoints, Season, SeasonObjective (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, RefreshBeam(), UpdateRelics(), using(), SpawnRelic(), while(), foreach(), DoGetRelicListDictionary() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), PackItems(), using(), Perpetuum.RequestHandlers, CheckContainerType() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, FindSpawnPosition(), GetActiveReinforcments(), OnSpawning(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), CheckReinforcements() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, GetEnablerExtension(), ToString(), ToDictionary(), GetHashCode(), Perpetuum.Services.TechTree, Extension(), CreateFromDataRecord() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetInsuranceDays(), catch(), GetFacilityInfo(), GetFeeExtensionBonus(), GetTimeExtensionBonus(), RealMaxSlotsPerCharacter(), InsuranceQuery() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, while(), TryAddLanguage(), RemoveRow(), Perpetuum.AdminTool.Translations, Load(), TryAddKey(), Save() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), while(), OnReceived(), TcpConnection(), OnHandleSocketException(), catch(), if() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, AddChild(), CheckLoadableAmmo(), ClearChildren(), ConsumeAmmo(), UnequipAmmoToContainer(), Perpetuum.Modules, InitAmmo() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackReward(), if(), PaybackHalfCollateral(), DeleteFromDb(), GetLocalPublicContainer(), PaybackCollateral(), TransportAssignment() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), Perpetuum.Zones.Terrains, SetValue(), GetValue(), CopyAreaToByteArray(), CopyFromStreamToArea(), fixed() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, AddProperty(), SetupEffect(), if(), RemoteSensorBoosterModule(), Perpetuum.Modules.EffectModules, OnError() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), AddToFinishedMissions(), GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, while(), if(), Factory(), Flush(), foreach() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, ProcessQueue(), IsUpdateValid(), foreach(), Perpetuum.Players, Create(), EnqueueMove(), StopAndDispose() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Position(), Vector2(), ToPosition(), SqrDistance(), Point(), foreach(), for() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, LoadZoneTargets(), CreateFromProgressUpdate(), CreateFromRecord(), foreach(), Init(), GetRunningMissionsSql(), SetCurrentTargetOrder() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), if(), BuildIntrusionPacket(), GetRandomModifier(), CalculateTime(), foreach() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnError(), Perpetuum.Modules, UnitVisibility(), AcceptVisitor(), GetDamageBuilder(), AddProperty(), foreach() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, foreach(), Log(), AttachListener(), while(), OnMessageReceived(), Perpetuum.Services.EventServices, Start() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, if(), while(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository(), ToInt(), ToLong() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, MarketModifyOrder(), Perpetuum.RequestHandlers.Markets, using(), if(), HandleRequest(), catch() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Set(), Describe(), Perpetuum.AdminTool.Entities, foreach(), if() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdateHostiles(), while(), if(), CombatAI(), BuildPath(), UpdatePrimaryTarget(), SetLockForHostile() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveAggModRow(), RemoveModPropertyRow(), foreach(), AddModPropertyRow() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), OnNpcCreated(), Flock(), Log(), OnAllMembersDead(), LootGenerator(), if() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), GetAll(), Delete(), Get(), DeleteByID(), Perpetuum.Items.Templates (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ExtractWithinRange(), GetDebugInfo(), OnInsertToDb(), OnLoadFromDb(), SetOnlineStatus(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Timeout(), ExecuteSingleRow(), ExecuteNonQuery(), return(), Perpetuum.Data, SetParameters(), CommandText() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetResultingDefinitionFromCalibrationDefinition(), IsPrototypeDefinition(), IsItemResearchable(), Perpetuum.Services.ProductionEngine, GetPrototypePair(), GetProductionPriceModifier(), GetProductionDuration() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), ShieldGeneratorModule(), SetupEffect(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), TeleportDescriptionRepository(), Perpetuum.Zones.Teleporting, in(), UpdateActive(), GetAll() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantInfoForClient(), foreach(), for(), if(), Perpetuum.Zones.Terrains.Materials.Plants, GetWinnerPlantTypeBasedOnFertility() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CorporationFittingPresetRepository(), CharacterFittingPresetRepository(), if(), Perpetuum.RequestHandlers.FittingPreset, Sender(), SendAllPresetsToCharacter() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, TradeAccept(), using(), lock(), HandleRequest(), if(), CheckTradersAndThrowIfFailed() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, Perpetuum.Zones, ToDictionary(), ZoneConfigurationReader(), ToString(), GetStorage(), GetAll() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), ToDictionary(), if(), Build(), Factory(), ConfigOnlyAllowAdmins() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoForArtifact(), foreach(), if(), PickClosestTerminalForProduction(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoWithSearchOriginAndRandom() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4(), Encrypt(), for(), lock(), Decrypt(), Perpetuum (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), TakeOverCeoRole(), GetVolunteer(), AddVolunteer(), GetExpiredVolunteers(), ClearVolunteer() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, MissionBonusCollector, foreach(), ActiveBonuses(), GetBonusWithConditions(), AddBonus(), RemoveBonus() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), CleanUp(), foreach(), MarketCleanUpService(), Perpetuum.Services.MarketEngine, if() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), Perpetuum.Zones.Effects, SetupEffect(), OnTick(), CorporationEffect, OnRemoved() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), SparkActivator(), ExtensionPointActivator(), if(), Perpetuum.Services.MarketEngine (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, CreateMessageToClient(), if(), switch(), HandleRequest(), Perpetuum.RequestHandlers.Socials, PerpetuumException() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, RegisterMapping(), GetAllMappingsAsync(), PmpNatDevice(), GetExternalIPAsync(), Open.Nat.Pmp, GetSpecificMappingAsync(), ToString() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, GetDecalibratedEfficiencies(), CreateFromRecord(), CalculateDecalibrationPenalty(), SetRounds(), if(), ProductionLine(), return() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, PerpetuumException(), if(), OnCommited(), Perpetuum.Accounting, OnBalanceUpdating(), GetBalance() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), HandleRequest(), for(), Perpetuum.RequestHandlers.Zone, if(), foreach() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, LoadRobotOrThrow(), Perpetuum.Robots, RobotHelper(), IsSelected(), GetOrLoadRobotForCharacter(), if() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, BuildMaterialLists(), ActivityTypeOption(), ScoringModeOption(), IsCategoryMatch(), ObjectiveFilterOption(), foreach(), OnPropertyChanged() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, CleanEnvironmentByUnit(), DrawBlockingByDefinition(), DrawEnvironmentByDefinitionAndPosition(), CleanBlockingByDefinition(), BlockingInfo(), DrawEnvironmentByUnit(), ZoneExtensions (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, CreateTransactionAsync(), action(), CreateTransaction(), Query(), TransactionScope(), using() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, BuildPropertiesDictionary(), Perpetuum.Robots, CheckCpuForModule(), CheckPowerGridForModule(), InitProperties(), CamouflageUpdate(), GetPropertyModifier() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamBuilder(), Beam(), Dispose(), Start(), Perpetuum.Zones.Beams, if() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Initialize(), if(), foreach(), HasDuplicateConfigColumns(), AddConfigRow(), Perpetuum.AdminTool.NewItem (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnFlockAllMembersDead(), foreach(), OnFlockAdded(), OnUpdate(), ToString(), RemoveFlock(), ResetDynamicDespawnTimer() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, SendAffectedPositions(), EnqueueTerraformingOperation(), ProcessAffectedPositions(), if(), foreach(), DequeueTerraformingOperations(), while() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, ApplySnapshot(), EntityDefaultRow(), CreateNew(), Perpetuum.AdminTool.Entities, OnPropertyChanged() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, for(), TryAdd(), if(), QuadTreeNode(), GetNodes(), Perpetuum.Collections.Spatial (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): Item.cs, StackTo(), Unstack(), UpdateAllProperties(), foreach(), AddPropertiesToDictionary(), CanStackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, BinaryStream(), AppendByte(), AppendByteArray(), AppendGuid(), AppendLong(), AppendInt(), for() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, TryDecrypt(), CreateAndEncryptFor(), GetCharacterFromEncryptedTicket(), Perpetuum.Zones, Encrypt(), if() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, IsHostileFor(), foreach(), catch(), Save(), Perpetuum.Zones.RemoteControl, OnUpdate(), using() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOpenSettingsClick(), InitializeComponent(), MainWindow(), Close(), OnLogoutClick() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), Perpetuum.AdminTool.Views, OnFirstLoaded(), OnAddMemberClick(), EquipmentSetsView(), InitializeComponent() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, GetDefaultValue(), AggregateFieldExtensions(), switch(), if(), Perpetuum, IsPublic() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, WeatherService(), WeatherEventListener(), ZonesModule, Perpetuum.Bootstrapper.Modules, foreach(), if() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, PBSTurret(), Enter(), IsHostileCorporation(), OnUpdate(), EnergyStateFactory(), IsHostile(), if() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, CheckNonConcreteAndThrow(), for(), PutPlantOrThrow(), PlaceConcreteOrThrow(), IsWallAmountMatch(), PlantSeedDeployer(), IsPositionValidForPlantingOrThrow() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), GetArtifacts(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, SetGang(), GetPlayer(), RemoveUnit(), IZone, Perpetuum.Zones, GetUnit() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, Perpetuum.AdminTool.Views, OnNewEntityClick(), OnApplyCategoryClick(), OnShowAllCategoriesClick(), OnReloadClick(), OnCategoryTreeSelectedItemChanged(), EntitiesView() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), OnPropertyChanged(), RobotTemplateSnapshot, Perpetuum.AdminTool.Templates, RobotTemplateRow(), OnIsQueuedChanged() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), ExtensionPickItem(), AddRow(), HasDuplicates(), Initialize(), foreach() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Update(), Perpetuum.Zones.ZoneEntityRepositories, if(), Delete(), GetAll() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, OnUpdate(), Kill(), foreach(), AuthorizedCorpOfficers(), JoinChannel() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), TimeoutException(), Perpetuum.Threading, if(), ReadLock(), Dispose() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), AreaBomb, foreach(), Initialize(), if(), IsHostileFor() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), Update(), Perpetuum.Services.Sparks.Teleports, Insert(), GetAllByCharacter(), GetAll(), Get() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, if(), Perpetuum.Accounting.Characters, TransferCredit(), SubtractFromWallet(), GetWallet(), CharacterWalletHelper() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnRollbackTransaction(), OnCompletedTransaction(), foreach(), OnPropertyChanged(), if(), OnEnlistTransaction(), BaseInfoToDictionary() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendNodeUpdate(), SetOnlineStatus(), SendAttackAlert(), SetToDeconstruct(), OnOnlineStatusChanged(), ForceDeconstruct(), OnConstructionLevelChanged() (+2 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, ArtifactScanner(), Scan(), SpawnNpcs(), CreateLoots(), Perpetuum.Zones.Artifacts.Scanners, foreach() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, if(), Load(), switch(), foreach(), Perpetuum.Bootstrapper.Modules (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker(), CheckItemEnablerExtensions(), Check(), CheckExtensions(), if(), Visit() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Stop(), Perpetuum.Services.Relics, Start(), IRelicManager, Update(), ForceSpawnRelicAt() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnRepair(), if(), AcceptVisitor(), OnAction(), OnError(), RemoteArmorRepairModule() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), SetData(), ToCorporation(), SetupMessageSender(), ToCharacters(), SetCommand(), MessageBuilder() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): Gate.cs, for(), DeleteAndCleanUp(), using(), OpenOrClose(), if(), UseGateWithCharacter(), Gate() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, Perpetuum.Zones.Effects, ToString(), GetTargets(), OnRemoved(), AuraEffect, EffectTargetSelector(), foreach() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, CalculateValue(), SetValue(), if(), NullProperty(), OnAfterPropertyChanging(), OnPropertyChanging(), OnPropertyChanged() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshAllAsync(), RefreshEntitiesAsync(), Perpetuum.AdminTool.Common, RefreshTemplatesAsync(), while(), foreach() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, GetRelicLoots(), GenerateLoot(), CreateRelicLootFromRecord(), foreach(), HasValidLoots(), IRelicLoot, RelicLootReader (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, Visit(), if(), OnMineralScanned(), foreach(), BuildScanOneTileResultPacket(), using() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, ActiveEnergyState(), foreach(), WarmUpEnergyState(), if(), PBSHighwayNode(), RefreshAll(), EnergyStateFactory() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, if(), ContainerFinder(), HandleRequest(), foreach(), ContainerMover, using() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, while(), RunSupportModules(), UpdateMovement(), foreach(), SupportAI(), if(), EnsureLock() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), CreateLogEventFromRecord(), if(), GetAll(), Perpetuum.Services.TechTree, GetLogEventRecords() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, Perpetuum.Services.ProductionEngine, IsSkipped(), EffectiveAmount(), ProductionComponent(), switch(), ProductionLiveComponent (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingHandler(), StandingsHolder(), SendStandingDataChangedToHosts(), GetOrAddStandingHolder(), OnStandingUpdated(), if(), foreach() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), NonPersistentArtifactInfo(), if(), Perpetuum.Zones.Artifacts, ToString(), DynamicArtifactInfo() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), EntityDetailViewModel(), Perpetuum.AdminTool.ViewModels, RemoveSelectedStat(), Save(), EnqueueDelete(), Discard() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, ApplyEffectModifiers(), AcceptVisitor(), CheckAccuracy(), GetDamageBuilder(), CalculateValue(), UpdateProperty() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, GetTrade(), ClearTrade(), AddTrade(), Perpetuum.Services.Trading, lock(), TradeService (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, foreach(), MembersCount(), GetFlockOrThrow(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), IntervalTimer(), IsPassed(), if(), action(), Perpetuum.Timers (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSReprocessEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSRepairEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, while(), if(), PruneInactiveHostiles(), UpdateMovement(), CoveringAI(), foreach(), WriteLog() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, foreach(), DeleteRegisteredMembers(), ClearMembersFromSql(), Perpetuum.Zones.ProximityProbes, PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), if(), Update(), Stop(), Perpetuum.Threading.Process, catch() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, Perpetuum.Groups.Gangs, InsertMember(), UpdateMemberRole(), IGangRepository, UpdateLeader(), DeleteMember() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, NewToken(), if(), ToString(), GetHashCode(), Perpetuum.Zones.Effects, EffectToken() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, GenerateRareMaterials(), CreateFromDbDataRecord(), foreach(), RareMaterialInfo(), RareMaterialHandler(), if() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnPointsPerUnitChanged(), OnPropertyChanged(), Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnUnitScaleChanged(), if() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, if(), CreateFromRecord(), for(), GoodiePackHandler(), foreach(), RedeemableItemInfo(), RedeemDone() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, CharacterWallet(), Perpetuum.Accounting.Characters, switch(), SetBalance(), OnBalanceUpdating(), OnCommited() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Start(), Stop(), RefreshQueue(), Update(), catch(), EnqueueAccount(), foreach() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, catch(), PBSMakeConnection, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), foreach() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), PerpetuumException(), HandleRequest(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, if() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), if(), BuildInsert() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, GetQueueInfoDictionary(), EnqueuePlayer(), RemovePlayer(), LoadPlayerAndSendReply(), SendReplyCommand(), Perpetuum.Zones (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, RandomizeDirection(), Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), BuildPacket(), foreach() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, ToSha1(), Authenticator(), Perpetuum.AdminTool.Data, catch(), AuthOutcome, if() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, InternalCreatePortMapAsync(), if(), DeletePortMapAsync(), CreatePortMapAsync(), CreatePortMapListen(), NotSupportedException(), while() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.22
Nodes (9): Lock.cs, Lock(), Cancel(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, Start(), switch(), LockEventHandler() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), if(), IntrusionSiteInfo(), Perpetuum.Zones.Intrusion, SaveToDb(), ToDictionary() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, GetQueryDictionary(), ReprocessSession(), foreach(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine, AddMember() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, CreateRobotTemplateRelationFromRecord(), RobotTemplateRelations(), Perpetuum.Items.Templates, Get(), Init(), GetAll() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, PowerGridProperty(), if(), SimulateFitting(), foreach(), DecayChanceProperty(), AddProperty(), CalculateValue() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, OnIsLoadingChanged(), catch(), CanRefresh(), foreach(), EconomySinkEffectivenessViewModel(), RefreshAsync() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), SeasonsViewModel(), BackToList(), foreach(), Perpetuum.AdminTool.ViewModels, OnShowPackagesChanged(), if() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, ChannelRepository(), Delete(), Channel(), Update(), Insert(), Perpetuum.Services.Channels (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToDictionary(), ToScanResult(), Perpetuum.Zones.Scanning.Results, Create(), if(), MineralScanResultItem() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), IdleAI(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), if() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), Perpetuum.Zones.Terrains, SetFlags(), TerrainControlInfo, ClearAllConcrete(), HasFlags() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, Perpetuum.Services.MissionEngine.Missions, IsExistingIndex(), LoadIssuer(), foreach(), CoinQuantity(), CheckConsistency(), ToString() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), CreateItemRequestHandler(), CreateItem(), HandleRequest(), GetTargetContainer(), Perpetuum.RequestHandlers (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, if(), Create(), foreach(), PerpetuumException(), SetData(), ToString() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSActiveObjectAction(), if(), GetDebugInfo(), AcceptVisitor(), PBSCoreTransmitter(), ToDictionary() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllSchoolExtensions(), GetRobotComponentExtensionBonus(), GetExtensions(), GetAllMajorExtensions(), Perpetuum.Services.ExtensionService, GetAllSparkExtensions(), foreach() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Stop(), Start(), RecalculatePricesAndRenewOrdersAsync(), Perpetuum.Services.MarketEngine, Update(), ConsolidateStatisticsAsync(), ConsolidateStatistics() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, using(), switch() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateInteractionBeam(), AcceptVisitor(), if(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), MissionStructure() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), SimpleSwitch, if(), CreateSuccessBeam(), CanUseAndCheckError(), AcceptVisitor() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsCollectorAvailable(), IsConfigMissionAvailable(), IsMissionRunningWithThisCategory() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), using(), TransportAssignment(), PrepareDeliverOneAssignment(), AdministerDelivery(), if(), foreach() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, NpcChatEcho(), HandleMessage(), using(), if(), Perpetuum.Services.EventServices, ChatEcho() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, foreach(), catch(), AutoMarketConfigViewModel(), LoadAsync(), Perpetuum.AdminTool.ViewModels, QueueSave() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, WriteLog(), GenerateNewNode(), GetNodesByArea(), RunAction(), TryGetNode(), if(), foreach() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, foreach(), ClearPlantsCircle(), ClearConcreteCircle(), action() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, GetFriends(), ICharacterSocial, GetFriendSocialState(), ToDictionary(), RemoveFriend() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), string(), Perpetuum.GenXY, ToDictionary(), IsEmpty(), GetHashCode(), ToString() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), RefreshNow(), Perpetuum.AdminTool.ViewModels, CanRefreshNow(), AutoMarketViewModel(), LoadAsync() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), foreach(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, foreach(), ApplyEffect(), OnEnterZone(), OnUpdate(), GetTargetUnits(), CheckDeploymentAndThrow() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DirectionTo(), Vector2(), DistanceFromLineSegment(), Perpetuum, TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), DistanceFalloff() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Write(), Perpetuum.Players, WriteLogEventToDb(), PlayerDeathLogger(), if(), GetHistory() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Start(), GetBonus(), EndEvent(), SetEvent(), GetTimeRemained(), Perpetuum.Services.EventServices, Stop() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, switch(), Factory(), HandleCombatEvent(), if(), Perpetuum.Zones.CombatLogs, CombatSummary() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), UnBanAll(), GetBannedCharacters(), Perpetuum.Services.Channels, ChannelBanRepository, UnBan() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), CreateItemShopEntryFromRecord(), EntriesToDictionary(), Buy(), IsInOperationRange(), ItemShopEntry(), Perpetuum.Services.ItemShop (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, foreach(), ComputeBulkChanges(), RawSqlChange(), if(), Perpetuum.AdminTool.Editing, BuildInsert() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneDamage(), AcceptVisitor(), ModifyDroneArmorMax(), Initialize(), ModifyDroneMiningAmount(), Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileWorldTeleport(), using(), GetTeleportDescription(), CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone, GetTeleport(), HandleRequest() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, FittingPreset(), CreateFrom(), Perpetuum.Robots.Fitting, ToGenxyString(), ToDictionary(), if() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), Perpetuum.AdminTool.NewItem, LoadFromClone(), foreach(), Initialize(), AddRow() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence(), NpcReinforcementWave(), IsActivePresence(), ToString(), SetActivePresence() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), SetTransactionType(), TransactionLogEventBuilder, SetCreditChange(), Build(), SetCreditBalance(), SetCharacter() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, if(), ApplySnapshot(), CreateNew(), SeasonRow(), SeasonSnapshot, RefreshOriginalFromCurrent() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), OnLoaded(), Perpetuum.AdminTool.Views, OnReloadClick(), if(), SeasonsView() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelLogger(), if(), LoggersModule, LoggerCache() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnNext(), Perpetuum.Services.EventServices.EventProcessors, OnError(), NotImplementedException(), HandleMessage(), IEventProcessor (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Get(), CachedCharacterProfileRepository(), NotImplementedException(), Perpetuum.Accounting.Characters, Remove(), GetAllByAccount() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, if(), HandleRequest(), foreach(), return(), ZoneSmooth, Perpetuum.RequestHandlers.Zone (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, IsMatchingWithItem(), ResearchKit(), if(), Perpetuum.Services.ProductionEngine.ResearchKits, GetResearchLevelByDefinition(), GetResearchLevel() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, Perpetuum.Zones.PBS, if(), AddStandingInfoToDictonary(), IHaveStandingLimit, IStandingController, PBSStandingController() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), SaveParticipantsToDb(), if(), foreach(), CombatLogSaver() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfo(), EffectHelper(), foreach(), GetEffectDefaultModifiers(), GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnCancelClick(), CategoryFlagsPickerWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnOkClick() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence(), DeactivatePresence(), SetActivePresence(), SapAttackerPresence(), ToString() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), Perpetuum.Containers, AcceptVisitor(), if(), GetOrThrow(), CreateWithRandomEID() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildInsert(), BuildDelete(), Perpetuum.AdminTool.Editing, if(), RawSqlChange(), foreach() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, Open.Nat.Utils, UnicastAddresses(), IPAddressesProvider, DnsAddresses(), IPAddresses(), GatewayAddresses() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreateBitmap(), Perpetuum.Zones, CreatePassableBitmap(), SaveBitmap(), SaveBitmapHelper(), if() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IChannelBanRepository, Ban(), GetBannedCharacters(), UnBanAll(), Perpetuum.Services.Channels, UnBan() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, foreach(), if(), BuildInsert() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, SetDespawnTime(), GetTargetUnits(), CheckDeploymentAndThrow(), foreach(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, FormatConfigValue(), AppendEntityInsert(), foreach(), Build(), RawSqlChange(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Remove(), return(), Set(), Perpetuum.EntityFramework, ToGenxyString(), EntityDynamicProperties, Clear() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), switch(), LoadIssuer(), InitIssuer(), GetSlimInfo(), GenerateMissionFromRecord(), ArgumentOutOfRangeException() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), return(), ProcessAreaHelper(), AcceptVisitor(), DoTerraform(), if(), Prepare() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), LandMine, Perpetuum.Zones.LandMines, OnUnitsFound(), IsInRangeOf3D(), OnUpdate(), AcceptVisitor() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): Creature.cs, switch(), SelectOptimalLockTargetFor(), UpdatePlayerVisibility(), UpdateUnitVisibility(), Perpetuum.Zones.NpcSystem, OnUnitVisibilityUpdated(), OnUnitLockStateChanged() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, LoadAllianceInfo(), SelectOpposingAlliance(), IsCorporationDefault(), GetIndustrialCorpByAlliance(), GetAllDefaultCorporationEid(), GetAllianceEidByPostFix(), GetAllianceEidByRace() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetApplicationsByCharacter(), foreach(), GetApplications(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, DeleteAll() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), if(), EccmModule(), CreateEffect(), GetProperties(), Perpetuum.Modules.EffectModules (+1 more)

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), Start(), Update(), SelectRandomDirection(), RandomMovement()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), using(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), AcceptVisitor(), catch(), CreateSuccessBeam()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, if(), OptimalRangeProperty(), ApplyEffectModifiers(), AddEffectModifier(), CalculateValue()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, if(), HandleRequest(), foreach(), FittingPresetApply()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), FlockSnapshot, Perpetuum.AdminTool.Npc, FlockRow()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), PerpetuumException(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), Format(), GetHistory(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Start(), SessionCountWriter(), Perpetuum.Services.Sessions, Stop()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementsRepository, NpcReinforcements()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, MissionLogList, RecordToMissionHistory(), HandleRequest(), GetMissionLog(), if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Get(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences, if(), PresenceConfigurationReader, GetAll()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), LoadCorporateInfo(), Get(), FlushCache(), GetAnyInfoDictionary(), Perpetuum.Groups.Corporations

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, CreateASICoin(), if(), CreateTMCoin(), AddInfoToDictionary(), RemoveFromContainer(), PerpetuumException()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, Perpetuum.Services.ExtensionService, GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), GetRobotComponentExtensionBonus()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), Factory(), if()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, TryDequeue(), while(), PriorityQueue(), if(), Enqueue(), Perpetuum.Collections

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnAddClick(), AddPresenceRowWindow(), foreach(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), return(), var(), PartRef(), ExportAsync(), ParsePartIds(), Perpetuum.AdminTool.Export

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, GetTierLabel(), BuildFilteredList(), CategoryFlagsMask(), while(), Perpetuum.AdminTool.Packages, return(), MatchesAnyRoot()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddLanguageWindow(), if(), OnAddClick()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), if(), lock(), DequeueAccountInfo(), while(), SignInInfo(), SendQueueInfoToWaitingClients()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), foreach(), AddFlockRowWindow(), OnCancelClick(), OnAddClick()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, AwardPseudoThreats(), AddOrRefreshExisting(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), var(), Perpetuum.AdminTool.ViewModels, catch(), EconomyNicFlowViewModel(), CanRefresh(), RefreshAsync()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), foreach(), ExtensionRevert, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), Perpetuum.Zones.Decors, GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), DecorDescription, FindQuaternionRotation(), GetServerPosition()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty(), if()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Perpetuum.Accounting, if(), CreateMtProductFromRecord(), Get(), GetAll()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, LockVisitor, ILockVisitor, VisitLock(), VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Perpetuum.Zones.Locking.Locks, ToString(), Equals(), AcceptVisitor(), if()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), Stop(), UpdateLoop(), RemoveProcess(), AddProcess(), Perpetuum.Threading.Process, Start()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, TimerAction(), Update(), CreateWithRandom(), _action(), if()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Perpetuum.Timers, Reset(), Update(), Start(), TimeKeeper(), SetStart()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostModByED(), GetProductionCostByED(), ProductionCost, ProductionCostReader(), IProductionCostReader, Perpetuum.Services.ProductionEngine

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, LoadRuleByName(), PlantRuleLoader(), foreach(), if(), LoadPlantRulesWithOverrides()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, GetAngle(), for(), LineTo(), Perpetuum, IsInRange(), if()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, OpenSettings(), LoginAsync(), Cancel(), LoginViewModel()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, DeleteRelatedExtensions(), SetRelatedExtensions(), ToDictionary(), Spark, foreach(), Perpetuum.Services.Sparks

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences, Update(), LoadAll(), GetPresences(), Factory(), OnPresenceExpired()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, RobotTemplateRelationsView(), Perpetuum.AdminTool.Views, while(), OnSaveClick(), InitializeComponent(), OnAddClick(), OnReloadClick()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, AcceptVisitor(), if(), SimpleTileTerraformingOperation(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), if(), GetRandomTargetPosition(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, Perpetuum.Zones.NpcSystem, GetNextPresence(), GetActivePresence(), GetAllActivePresences(), HasActivePresence()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, Perpetuum.AdminTool.Economy, LoadConfigAsync(), LoadPricesAsync(), EconomyInsuranceRepository(), while(), RecalculateAsync()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Perpetuum.AdminTool.Common, if(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, ConvertBack(), Convert()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Get(), CreateRobotTemplateFromRecord(), Perpetuum.Items.Templates, RobotTemplateReader, GetAll(), if()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, SendUpdateToOwnerAsync(), RelocateItem(), RobotInventory, Perpetuum.Robots, AddItem(), AcceptVisitor(), ReloadItems()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectFactory(), ApplyTo(), AppendToStream(), EffectEventHandler(), Update(), Perpetuum.Zones.Effects, OnTick()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), Perpetuum.Modules, SetupEffect(), if(), AddProperty(), CreateAndConfigureRcu()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, RemovePlayerInfo(), OnUpdate()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Add(), Delete(), NpcSafeSpawnPointsRepository()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, GetByCharacter(), GetByAccount(), Add(), SessionManager(), Stop(), OnSessionAdded(), if()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, SetBalance(), OnBalanceUpdating(), CorporationWallet(), GetBalance(), OnCommited()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, DoTeleportAsync(), catch(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), Factory(), if()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, TargetBlinderModule(), AcceptVisitor(), AddProperty(), if()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithOptimalRange(), WithExplosionRadius(), WithDamage(), if(), WithAttacker(), WithFalloff()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), DoExtractMinerals(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledDrillerModule(), OnAction()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), DoHarvesting(), AcceptVisitor(), OnAction(), RemoteControlledHarvesterModule(), Perpetuum.Modules

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, GetAllByAccount(), GetAll()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, for(), if(), GrowSpawnState(), NPCBaseGrowthState(), NPCBaseSpawnState(), OnSpawned(), GrowthState()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToDictionary(), Perpetuum.Zones.Scanning.Results, ToPacket(), ToItem(), ToString(), MineralScanResult()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), AddSetThresholdWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), Delete(), Add(), GetAll()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationRentHangar(), HandleRequest(), using(), PerpetuumException()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), LoadItemAndResearchKit(), PerpetuumException(), EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), if()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnSaveClick(), while(), Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), NpcLootView(), OnAddClick()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), AddSetMemberWindow(), if(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Disconnect(), Send(), TcpConnectionEventHandler(), Perpetuum.Network, Receive()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, Perpetuum.Containers, if(), AcceptVisitor(), Create()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, HandleRequest(), GateSetName, Perpetuum.RequestHandlers.Zone, using(), PerpetuumException(), if()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views, if(), Close(), InitializeComponent()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, MineralScanResultDelete, if()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), Perpetuum.Bootstrapper.Modules, InitItems(), foreach(), EntitiesModule, Load()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, ItemShopBuy, if(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), using(), HandleRequest(), GangLeave(), if(), Perpetuum.RequestHandlers.Gangs

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, if(), HandleRequest(), ZoneDecorDelete, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, BuildScanArtifactResultPacket(), Perpetuum.Zones.Scanning.Scanners, using(), foreach(), CreateArtifactScanner(), Visit()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), if(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), SetupEffect()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, foreach(), BlurTerraformingOperation(), AcceptVisitor(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, if()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), if(), HandleRequest()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, GetAll(), Delete(), IChannelRepository

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Templates

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), return(), Perpetuum.Containers.SystemContainers, GetByName(), AcceptVisitor(), if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendStartProgressBar(), SendPacket(), SendEndProgressBar(), foreach(), Perpetuum.Players.ExtensionMethods

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Delete(), CreateVolunteerCEOFromRecord(), NotImplementedException(), Insert(), Perpetuum.Groups.Corporations, Update(), Get()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): Robot.cs, ResetTimer(), StopAllModules(), InitComponents(), if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, foreach(), Compute(), EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), Perpetuum.Robots.EquipmentSets, if()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator(), while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), GenerateNoise(), foreach()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, AnonymousProcess(), Create(), Stop(), Start(), Update()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), ProcessEnquedAreas(), ProcessStuff(), Init(), if(), foreach(), for()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, SupportRemoteControllerModule(), if(), AddProperty(), CreateAndConfigureRcu()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetNextSpawnTime(), GetRespawnTime(), OnMemberDead(), ToString(), Update(), ToDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Commit(), GetValue(), Perpetuum.Data, SetValue(), Transactional, Rollback(), Prepare()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, SetArea(), SetValue(), GetArea(), GetValue(), ILayer

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, foreach(), DeleteTreeButNotRoot(), ForceUpdate(), DeleteTree(), Perpetuum.EntityFramework, LoadOrThrow()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, ScanItems(), Perpetuum.Zones.Scanning.Modules, if(), foreach(), BuildScanResultPacket(), OnTargetScanned()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, GenerateMineralNode(), Execute(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, VisitMineralLayer(), if()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, GetLineOfSight(), ExpiringLosHolder(), Perpetuum.Units, ResetLineOfSight(), UnitVisibility(), if()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Stop(), Start(), foreach(), catch(), Perpetuum.Accounting, Update(), using()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), InitializeComponent(), if(), OnCancelClick()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, AcceptSocketCallback(), catch(), Start(), Perpetuum.Network, if(), ListenerHelper()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem, if()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), HandleRequest(), if(), Sender()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, GetAll(), Delete(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralNodeRepository, Insert()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, RefreshAsync(), Translate(), OnIsLoadingChanged(), OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), Perpetuum.AdminTool.ViewModels

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, ProcessFirstDamage(), CalculateAbsorbedDamage(), CalculateKersValue(), Perpetuum.Zones.DamageProcessors, foreach(), TakeDamage(), while()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), if(), AddAutoMarketItemViewModel(), foreach()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, HandleRequest(), GangSetRole(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), if()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangSetLeader(), if()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), return(), IsZero(), IsApproximatelyEqual(), if(), Clamp(), IsInRange()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest(), using(), StartMission(), while(), StartAsync()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), Perpetuum.RequestHandlers, foreach(), DockAll(), catch(), HandleRequest()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, if(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), PerpetuumException(), Visit(), MissionLocation()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, foreach(), GetAdditiveComponent(), GetFacilityInfo(), GetMaterialExtensionBonus()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DemobilizerEventArgs, DamageTakenEventArgs, CombatEventArgs, SensorDampenerEventArgs, KillingBlowEventArgs, Perpetuum.Zones.DamageProcessors

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, ModuleActivator(), if(), Visit(), Update(), TryActiveModule()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), Update(), MarketRobotPriceWriter(), foreach(), if(), Perpetuum.Services.MarketEngine

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, if(), GetArtifacts(), GetArtifactLoots(), GetArtifactInfo(), CreateArtifactFromRecord()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, CheckTradersAndThrowIfFailed(), catch(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades, lock(), HandleRequest()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRandomTile(), TargetRichestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetPoorestTile()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, MineDetectorModule(), if(), AddProperty(), AcceptVisitor()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor(), PerpetuumException(), LimitedCapacityContainer, Perpetuum.Containers, GetMaximalQuantity()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), if(), switch(), VisitMobileTeleport(), VisitTeleport(), ValidatePlayer(), TeleportUse()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), ZoneDrawRamp, RampSample, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), PerpetuumException()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), Initialize(), AddTechTreeRow(), AddResearchCost(), AddEnablerExtension()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, DeletePortMapAsync(), catch(), CreatePortMapAsync(), RenewMappings(), RenewMapping(), ReleaseMapping(), foreach()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel(), Save()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): Mapping.cs, IsExpired(), ToString(), ShoundRenew(), switch(), GetHashCode(), Equals(), Open.Nat

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, LoadAsync(), catch(), AutoMarketTradeListViewModel(), AddItem(), QueueSave(), Remove(), Perpetuum.AdminTool.ViewModels

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), Perpetuum.Zones.Intrusion, AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), IncrementPlayerScore()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), catch(), CanRefresh(), AutoMarketRawMaterialsViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), OnIsLoadingChanged()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, ComposeValue(), BitItem(), AttributeFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, if(), foreach()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), PresenceRepository(), PresenceLoad

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceSnapshot, RefreshOriginalFromCurrent(), CreateNew(), ApplySnapshot(), PresenceRow(), Perpetuum.AdminTool.Npc

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), PerpetuumException(), if(), GangKick(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), if(), HandleRequest(), GangDelete(), Perpetuum.RequestHandlers.Gangs

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), CorporationVoteCast, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, CommandsModule, GetCommands(), foreach(), typeof(), Perpetuum.Bootstrapper.Modules, Load()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, TechTreeDonate(), using(), Perpetuum.RequestHandlers.TechTree, if(), foreach(), HandleRequest()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, ClearLog(), in(), ContainerLogEntry, LogsToDictionary(), and(), SaveToDb(), Perpetuum.Containers

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), if(), Get(), Clear(), CharacterExtensions(), Perpetuum.Services.ExtensionService

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteAndInform(), DeleteInsurance(), InsuranceHelper(), if(), return(), SendInsuranceListToCharacter(), IsInsured()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), return(), GetTrainingCorporation(), AcceptVisitor(), Perpetuum.Zones.Training, if()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), GetRandomPointSpotsFromTargets(), GetTerminalPositionsFromZone(), MissionSpot(), if(), MissionSpotStat()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), PayQuantityAndReward(), MissionTargetRewardCalculator(), if(), Log(), PayAsMineral(), PayAsArtifact()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Perpetuum.Services.EventServices, if(), DiscordPinStateRepository, return(), Upsert(), public()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, TimeTracker(), Update(), ToString(), Extend(), Perpetuum.Timers, Reset()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Undock, if(), Perpetuum.RequestHandlers

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, using(), MarketInsertAverageForCF(), if()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, MineralScanResultMove, using(), Perpetuum.RequestHandlers, if(), foreach(), HandleRequest()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), Find(), RandomPassablePositionFinder(), while(), Perpetuum.Zones.Finders.PositionFinders, if()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, Perpetuum.RequestHandlers.Zone, using(), ZonePlaceWall, HandleRequest(), for(), if()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, InterzonePresenceManager(), foreach(), Stop(), Start(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, GetXmlDocument(), MappingException(), foreach(), catch(), BuildMessageBody(), BuildHttpWebRequest()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), SuggestName(), OnDefinitionNameChanged(), LoadFromClone(), OnCategoryFlagsChanged(), BasicPanelViewModel(), Perpetuum.AdminTool.NewItem

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, while(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), if(), CombatDroneAI(), BuildPath(), SetLock()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), Entry(), Describe(), CategoryFlagsCatalog(), Perpetuum.AdminTool.Entities, if()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnTick(), Perpetuum.Zones.Effects, if(), GangEffect, GetTargets(), OnRemoved()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnUnitEffectChanged(), OnEnterZone(), AcceptVisitor(), AddLock()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, CentralBank, ICentralBank, AddAmount(), Update(), SubAmount(), Perpetuum.Common

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, ToDictionary(), while(), if(), IsBlocking(), GetNextState(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, using(), StackItems, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType(), HandleRequest()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Perpetuum.Services.Looting, ISplittableLootGenerator, GetGenerators(), Generate(), ILootGenerator, GetInfos()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, HandleRequest(), foreach(), using(), RedeemableItemRedeem(), if(), Perpetuum.RequestHandlers

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), Perpetuum.Units, UnitProperty(), foreach(), CalculateValue(), if()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetInfo(), AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked(), TechTreeService(), GetUnlockedNodes()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, if(), foreach(), Command(), CheckArguments(), Perpetuum, ToString()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), MissionSwitch(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), GetUseResult()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, OnAltitudeAreaUpdated(), CalculateSlope(), if(), return(), SetValue(), OnAltitudeUpdated(), Perpetuum.Zones.Terrains

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), SetTargetDefinition(), ToDictionary(), CollectComponentsFromIndustrialMissions(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetComponentsFromRunningTargets()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, switch(), ResetMyDictionary(), SetTargetPosition_ConfigTarget(), PerpetuumException(), Log(), if(), CheckTargetConsistency()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), FromCurrentTime(), Perpetuum.Services.Daytime, GetDayState(), if(), GameTimeInfo()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), if(), AddSetThresholdViewModel(), foreach()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), AddAutoMarketItemWindow(), OnAddClick()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), return(), NpcsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetAll(), foreach(), Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap, MobileTeleportZoneMapCache(), GetDestinationZones()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, OnPropertyChanged(), GetTargetUnits(), foreach(), CollectCoreConsumption(), OnApplyEffect()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates, if(), HandleRequest()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, GetCurrentWeather(), SetCurrentWeather(), IWeatherService, Perpetuum.Zones, Perpetuum.Services.Weather

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), SetFriendSocialState(), Perpetuum.Services.Social, GetFriends(), foreach(), GetFriendSocialState(), RemoveFriend()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, ProductionAbort(), MissionForceAbort(), CleanUp(), if(), CharacterCleaner()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), EffectBuilder(), Build(), WithOwner(), WithPropertyModifier(), if(), WithDuration()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), Unequip(), SetupEffect(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), SetRenewRequired(), switch()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ChannelMember(), HasRole(), Perpetuum.Services.Channels, ToString(), WithRole()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, IsNullOrEmpty(), default(), action(), for(), while(), return(), Perpetuum

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), IsAnyPrivilegeSet(), IsAdminOrGm(), IsAny(), return(), Perpetuum

### Community 670 - "Entity (Community 670)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), Exit(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), Enter(), SelectPrimaryTarget(), ToActiveAI()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsHostile(), EnqueueKill(), if(), SetEP(), SearchForMissionOwnerAndSubmitKill(), Npc(), IsWalkable()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, if(), CalculateValue(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties, switch(), IsRelated()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, Log(), IRoamingPresence, OnSpawned()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, TakeOverCeoRole(), using(), Perpetuum.Groups.Corporations, ClearVolunteer(), AddVolunteer(), catch(), GetVolunteer()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, if(), DeliveryHelper(), EnqueueProgressInfo(), Factory(), AddKeys(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), SAPRelic, Perpetuum.Services.Relics, BuildAndAddToZone(), if(), PopRelic()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, if(), GetHashCode(), ExtensionBonus(), Equals(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), Perpetuum.RequestHandlers.Trades, if(), CheckTradersAndThrowIfFailed(), catch(), HandleRequest()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), ToString(), PayOut(), Perpetuum.Services.Insurance, InsurancePayOut()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), if(), Perpetuum.Zones.ZoneEntityRepositories, CreateUnit(), catch(), GetAll()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, if(), HandleRequest(), CorporationVolunteerForCeo(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), FindArtifactPosition(), while(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts(), GetNextArtifactType()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, RemoveSelected(), Load(), Perpetuum.AdminTool.ViewModels, TryAddLanguage(), TryAddKey(), TranslationsViewModel(), Save()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, GetHistory(), Factory(), CorporationLogger(), SetMemberRole(), WriteLogEventToDb(), Perpetuum.Groups.Corporations.Loggers

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, while(), ZoneEnterQueueService(), SendReplyCommand(), OnQueueChanged(), lock(), if(), LoadPlayerAndSendReply()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), return(), Perpetuum.Zones.Terrains, HasFlags(), Equals(), BlockingInfo()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Format(), ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory(), LogMessage(), Perpetuum.Common.Loggers

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, if(), AcceptVisitor(), Perpetuum.Items, PickRandomItem(), WeightInfo(), LotteryItem()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), DisplayException(), catch(), if()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, Perpetuum.Zones.Intrusion, ResetDecayTimer(), if(), DoDecay(), OutpostDecay(), OnUpdate()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), foreach(), ChangeModule(), EquipModule(), IsRobotAllowed(), return(), InitModules()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, SetBonusEffectApplicator, Update(), foreach(), ApplySetEffect(), Perpetuum.Robots.EquipmentSets, if()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, LoadAllConfig(), Insert(), foreach(), Get(), PerpetuumException(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), Perpetuum, CachedReadOnlyRepository(), Get(), GetAll(), NotImplementedException()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), EnqueueMissionEventInfo(), CollectTargetsFromAllGangMembers(), SignalParticipationAsync(), if(), MissionHandler(), foreach()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, IsItemTrashed(), Get(), Trashcan, Perpetuum.Containers.SystemContainers, return(), MoveToTrash()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), AppendToPacket(), LootItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), SparkSetDefault(), Perpetuum.RequestHandlers.Sparks, using(), if()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), GetAll()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootSnapshot

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), Perpetuum.RequestHandlers.Markets, if(), ActivityEvent(), HandleRequest(), MarketBuyItem()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), using(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), if(), PollAnswer, Perpetuum.RequestHandlers, using()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, Create(), _onUpdate(), _onEnter(), IState, _onExit()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, GetAccessLevel(), Get(), GetBySteamId(), IAccountRepository

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), Perpetuum.Services.MissionEngine.Missions, if(), MissionResolveInfo, FromRecord()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), Perpetuum.Groups.Gangs, RemoveInvite(), IGangInviteService, GetInvites()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), CharacterWizardData(), LoadCwData(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), GetAll(), UpdateGlobalPurchaseCount(), if(), PerpetuumException(), ItemShop()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), OnReloadClick(), Perpetuum.AdminTool.Views, PresenceFlocksWindow(), InitializeComponent()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, DisplaySlopesFromBuffer(), ExecuteTerraforming(), return(), CalculateBufferOffset(), if(), FillBufferWithCurrentAltitude()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, using(), ProductionInsuranceBuy(), if(), HandleRequest()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineStart(), using(), if()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AcceptVisitor(), OnError(), OnAction(), Perpetuum.Modules, AddProperty(), ModifyValueByReactorRadiation()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), OnTick(), InvulnerableEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), HandleRequest(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetSave()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), if(), DeleteAllRegistered(), CorporationDocumentConfig(), CorporationDocument(), foreach()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddNpcLootRowWindow()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), AddKeyWindow(), OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, OnAction(), if(), NeuralyzerModule(), foreach()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Perpetuum.Zones.NpcSystem.Flocks, Factory(), action(), FromDictionary(), WithIDGenerator(), SetHomeRange()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, foreach(), if(), GangRepository(), InsertMember(), PerpetuumException(), NotImplementedException()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), RemoveInvitesByGang(), if(), foreach(), Perpetuum.Groups.Gangs

### Community 917 - "Entity (Community 917)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsBlocked(), ClearPlantBlocking(), DamageToPlantOnArea(), if(), for(), IsPassable()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), if(), MissionReset(), Perpetuum.RequestHandlers.Missions, using()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, SetActivePresence(), IsActivePresence(), DeactivatePresence(), INpcPresence

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, if(), using(), Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnDamageTaken(), IncrementPlayerScore(), foreach(), IncrementNpcScore(), Perpetuum.Zones.Intrusion, OnTakeOver()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), Perpetuum, PerpetuumException(), Argument(), if()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), RobotTemplateRequestHandler(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, HandleRequest(), foreach(), using(), MarketFlush(), Perpetuum.RequestHandlers.Markets

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), SetupEffect(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), foreach(), Perpetuum.AdminTool.ViewModels, catch(), PresenceFlocksViewModel()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, OfNullableLong(), Of(), Identifier(), OfNullableInt()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, OnEnterZone(), IZoneEffectHandler, AddEffect(), Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithDuration(), BeamBuilder(), WithSourcePosition(), WithTargetPosition(), WithPosition(), if()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Search(), Receive(), Open.Nat.Discovery, AnalyseReceivedResponse(), ISearcher

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnConfirmClick(), ConfirmSqlWindow(), InitializeComponent()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveResearchCost(), HasDuplicatePointTypes(), foreach(), if(), RemoveEnablerExtension()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, InsertAveragePrice(), IsVisible(), Perpetuum.Services.MarketEngine, GetBaseEid(), GetAveragePriceByMarket(), CreateCollector()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), Perpetuum.Groups.Gangs, if(), GangInviteInfo(), ForceRemove()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), foreach(), OnGangDisbanded(), RemoveInvite(), Perpetuum.Groups.Gangs, Stop()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), if(), Perpetuum.Zones.Effects, OnTick(), CoTEffect

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, GetEnumDictionary(), Perpetuum.Zones, if(), DistanceConstants, foreach()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), if(), InitializeComponent(), LoginWindow()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), AddTemplateRelationRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, ForceFactionStandings(), Perpetuum.RequestHandlers.Standings, foreach(), HandleRequest(), using()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), LoadAccount(), SignInSteam(), Perpetuum.RequestHandlers, if()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, NewTemplateWindow(), InitializeComponent(), OnCreateClick(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove, if()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateLongIDGenerator(), IntIDGenerator(), LongIDGenerator(), Perpetuum.IDGenerators, CreateIntIDGenerator()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Contains(), Clear()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, CreateMemberInZone(), if(), RespawnAllDeadNpcs(), NormalFlock(), ModifyRespawnMultiplier(), Log()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), foreach(), if(), Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitTeleport(), VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), using()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, using(), SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, HandleRequest(), using(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetTerritoryVisibility

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), ZoneSetRuntimeZoneEntityName, if(), Perpetuum.RequestHandlers.Zone

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), if(), ConvertBack(), Perpetuum.AdminTool.Common, EnumIntConverter

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, Open.Nat.Utils, UnicastAddresses(), DnsAddresses(), GatewayAddresses(), IIPAddressesProvider

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, AddPresence(), GetPresences(), IPresenceManager, CreatePresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, MatchesFilter(), CategoryFlagsPickerViewModel(), OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, HarvestLogEntry, EnqueueHarvestLog(), Factory(), Perpetuum.Zones, Update(), while()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, if(), Perpetuum.RequestHandlers.Channels, foreach(), HandleRequest(), ChannelCreateForTerminals()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), CharacterCheckNick(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), FeedWithItems(), GetDebugInfo(), PBSActiveObjectAction(), CoreFromEnergyWell(), Perpetuum.Zones.PBS.Reactors

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, HandleRequest(), return(), GetDefinitionConfigDict(), GetDefinitionConfigUnits()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), GetCurrentDayTime(), Subscribe(), Update(), OnSubscribe(), Perpetuum.Services.Daytime

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), ProductionRemoveFacility(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, Perpetuum.RequestHandlers, using(), if(), RemoveAmmo(), HandleRequest()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), GenerateRandomPointsOnly(), SendDrawFunctionFinished()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), HandleRequest(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Perpetuum.Zones, GetNameByZoneId(), Get(), return(), ZoneStorage

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), NodeUnlocked(), ITechTreeService, GetUnlockedNodes(), Perpetuum.Services.TechTree

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetMaxRegisteredCount(), GetRegisteredCharacters(), ReloadRegistration(), Perpetuum.Zones.PBS

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), FittingPresetDelete, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), using()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, InsertToDb(), GetAllByCharacter(), Converter, Convert(), DeleteFromDb()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), HighScoreService, GetCharacterHighScores(), where(), UpdateHighScore(), Perpetuum.Services.HighScores

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSetDefenseThreshold, if(), using(), HandleRequest()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), HandleRequest(), MarketGetDefinitionAveragePrice(), if(), Perpetuum.RequestHandlers.Markets

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), BaseListFacilities(), HandleRequest(), switch(), Perpetuum.RequestHandlers

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): Module.cs, foreach(), AddProperty(), ApplyRobotPropertyModifiers(), OnUpdateProperty(), Module(), if()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, GathererModule(), CalculateEp(), OnGathererMaterial(), Perpetuum.Modules, if()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoSpawning(), DoBeams(), OnSpawning(), ExpireWave(), if(), CheckReinforcements()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), SpreadAggro(), NpcReinforcementSpawner(), CleanupAllAttackers(), foreach(), if()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Perpetuum, ToString(), Parse(), Message()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetAlive(), PopRelic(), incrementLifeSpan(), if(), using(), SetLoots()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), PopRelic(), if(), ArenaRelic, Perpetuum.Services.Relics.Relics

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, ExpiringPBSDockingBase(), OnFirst(), using(), if(), SendMailStatusAsync(), BuildStatusMessage()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), using(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), AccountConfirmEmail(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, AcceptVisitor(), GetTeleportDescriptions(), if(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Start(), Perpetuum.Threading.Process, IProcess, Stop()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, catch(), Perpetuum.Host, OnStateChanged(), if()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnSpawned(), if(), OnUpdate(), foreach()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), GetFinishedAndLastMissions(), TriggeredMissionStart(), SelectAndStartConfigMission(), SelectAndStartRandomMission(), PerpetuumException()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), switch(), FindMyStructure(), ReadMissionInProgressByRecord(), if(), for()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateSparksListMessage(), if(), CreateUnlockedSparkFromRecord(), SparkHelper(), UnlockSpark(), SetSparkState()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, if(), while(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), Update()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, CreateBeam(), LargeHarvesterModule(), Perpetuum.Modules, if(), DoHarvesting(), catch()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, if(), CoreBoosterModule(), ConsumeAmmo(), OnAction(), Perpetuum.Modules

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), Build(), IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository, Perpetuum.Zones.Teleporting, UpdateActive(), GetAll(), Insert()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), InsuraceFacility(), return(), InsuranceBuy(), GetInsurancePrice(), foreach()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, GetFlockLootInfos(), GetIntrusionLootInfos(), GetNpcLootInfos(), Perpetuum.Services.Looting

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, DirectPresence(), _flockConfigurationBuilderFactory(), CreateFlockConfigurationBuilder(), LoadFlocks(), Perpetuum.Zones.NpcSystem.Presences, for()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), Perpetuum.IO, MoveLayerFile(), CreateLayerPath(), ReadLayerAsByteArray()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), EconomyNicFlowView(), await(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), return(), Position(), Perpetuum.EntityFramework, EntityDefaultOptions()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest(), using()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, LoadPrices(), GetDefaultPrice(), Perpetuum.Items, GetAverageWorldPriceByComponents(), GetAveragePrice(), Factory()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), for(), ZoneRestoreOriginalGamma, Perpetuum.RequestHandlers.Zone, if()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), DefaultZoneUnitReader(), foreach()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AddOrRefreshExisting(), if(), Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, AwardPseudoThreats()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), IThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), Remove()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Update(), foreach(), Add(), TimerList, Perpetuum.Timers

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), CorporationHangarSetAccess, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairModule(), UpdateProperty(), Perpetuum.Modules, ArmorRepairerBaseModule(), AddProperty(), AcceptVisitor()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), HandleRequest(), foreach(), if(), Perpetuum.RequestHandlers.Zone

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), PerpetuumException()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcPlaceSafeSpawnPoint, HandleRequest(), using(), AddSafeSpawnPoint()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Load(), Perpetuum.AdminTool.Settings, AppSettingsStore, if()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, if(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, BuildCommand(), values()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime(), if(), AcceptVisitor()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetReinforceCounter, using()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Enter(), Update(), ToAttackCombatDroneAI(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Divide(), Average(), Min(), Max(), DivideTicks(), Perpetuum

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), IArtifactReader

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), InitializeComponent(), Perpetuum.AdminTool.Views, OnBackClick(), SeasonDetailView()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, OnPropertyChanged(), if(), HasValue(), Perpetuum.AdminTool.Translations

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), Perpetuum.RequestHandlers, switch(), TryGetRobotFromZone(), HandleRequest(), foreach()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, Factory(), SendFinishCommand(), GetItems(), TransferItems(), SetOffer()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, AddInfoToDictionary(), CachedTechTreeService(), NodeUnlocked(), GetUnlockedNodes()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), PerpetuumException(), if(), BuildCommand(), Perpetuum.Common.Loggers

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), HandleRequest(), ForceDock, ForceDockAdmin(), Perpetuum.RequestHandlers

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), Exit(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, ItemRepairer, foreach(), Repair(), Visit(), Perpetuum.Items

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), SelectRandomFlockByPresence(), foreach(), Perpetuum.Zones.NpcSystem.Presences, if()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, UpdateAllProperties(), GetProperties(), CreateEffect(), Perpetuum.Modules.EffectModules, ShieldHardenerModule()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), SampleEnvironment(), IEnvironmentHandler, Perpetuum.Zones.Environments, ListEnvironmentDescriptions()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Insert(), Update(), Delete()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, Insert(), Delete(), Update()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), Perpetuum.Zones, while(), Update(), MiningLogEntry, Factory()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), ToCharacter(), Perpetuum.Accounting.Characters, if(), foreach()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, EconomyInsuranceView(), OnLoaded(), Perpetuum.AdminTool.Views, if(), InitializeComponent()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), InitializeComponent(), OnCancelClick(), AttributeFlagsPickerWindow()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Get(), CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting, Insert(), GetAll()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetSetIdsForDefinition(), GetThresholds()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckContainerType(), CheckActiveModules(), CheckCombatState(), CheckPvpState(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), CylinderIntersection(), LOSResult, GetAltitude(), LineOfSight(), Perpetuum.Zones

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, Perpetuum.Modules.Weapons, FirearmWeaponModule(), GetDamageBuilder(), CheckAccuracy(), AddProperty()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), if(), foreach(), ValidateStep1(), ScoringModeOption(), OnPropertyChanged()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), ExportScriptViewModel(), CopyToClipboard(), SaveAs(), Perpetuum.AdminTool.Export

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Refresh(), Perpetuum.AdminTool.ViewModels, foreach(), LoadAsync(), SeasonStatisticsViewModel()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), RebuildPickItems(), if(), foreach(), catch(), RefreshFilter()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), OnModuleDefinitionChanged(), while(), RobotTemplateSlotViewModel()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), AddSafeSpawnPoint()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), SetupEffect(), if(), Perpetuum.Modules.EffectModules, ArmorHardenerModule

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), AcceptVisitor(), GetNoticedUnits(), ProximityProbe, UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Perpetuum.Items, Initialize(), ServerWideEpBooster, AddProperty(), Activate()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), RespecToken, PerpetuumException(), if(), Perpetuum.Items

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, using(), ZoneSetLayerWithBitMap()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), EnergyStateFactory(), foreach(), ActiveEnergyState(), if(), WarmUpEnergyState()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), Perpetuum.Zones.Teleporting, if(), ToDictionary(), SelectMany()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, InitializeMaterialLists(), OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), OnTargetDefinitionIdChanged(), OnActivityTypeChanged()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo, HandleRequest(), if()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite(), if(), HandleRequest()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), HandleRequest(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, Perpetuum.RequestHandlers.TechTree, using(), TechTreeResearch, HandleRequest(), foreach()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, if(), ExtensionBuyEpBoost()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, NewEntityWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), LevelTerraformingOperation(), if(), ProduceDirection()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, HandleRequest(), AccountGet(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, Perpetuum.Zones, GetPlayer(), ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), GetPlayerOrThrow(), GetCharacters()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), Perpetuum.Items, Pack(), if(), foreach(), ItemPacker

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, IHighScoreService, Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), UpdateHighScore()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, AddWithStack(), if(), foreach(), AddMany()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), Init(), Perpetuum.Services.ProductionEngine, for(), Factory(), ToDictionary()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), AcceptVisitor(), DoTerraform(), Perpetuum.Zones.Terrains.Terraforming, TerrainDegradeOperation()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), HandleRequest(), Perpetuum.RequestHandlers, if(), PerpetuumException()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), if(), GetAllActivePresences(), HasActivePresence()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, HandleRequest(), if(), AccountBan(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach(), MissionFlush()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDropRoles, if()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), if(), Perpetuum.Services.Relay, GoodiePack, for()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, Clear(), AddNewEntityName(), Add(), ChangeQueue

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawAllDecors, catch(), foreach()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), OnError()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Calculate(), Heuristic(), _calculator(), Perpetuum.PathFinders

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), CorporationSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), Perpetuum, action(), for(), if()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, GetTrade(), ClearTrade(), AddTrade(), ITradeService

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), Build(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, lock(), if(), PublishMessage(), NotifyListeners(), catch(), EventListenerService()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, if(), catch(), Discover(), Exception(), foreach(), UpnpSearcher()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRepair, OutpostPrototyper, OutpostMill, OutpostRefinery

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Corporations, CorporationSetMembersNeutral(), using()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), foreach(), CleanEnvironmentWithMirrorAndTurns(), if(), DrawEnvironmentWithMirrorAndTurns(), using()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), AcceptVisitor(), Equals(), Perpetuum.Zones.Locking.Locks, TerrainLock()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, if(), RandomResearchKit(), GetCalibrationDefaults()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, return(), if(), GetAllPublicDockingBases(), CreateUnit(), DockingBaseHelper(), UnitHelper()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), GetKioskInfo(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), if()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), if(), Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder(), GetBossInfoByFlockID()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Dispose(), AnonymousDisposable(), Create(), if(), Perpetuum.Threading

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), Error(), Exception(), Perpetuum.Log, Logger(), DebugInfo()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): LandMine.cs, IsDetected(), GetThis(), if(), CheckDeploymentAndThrow(), UpdateVisibility(), OnDead()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, CreateTerrainDataFilename(), while(), if(), foreach(), LayerFileIO(), for()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), OnItemCountChanged(), Perpetuum.AdminTool.Packages, OnNameChanged(), OnPropertyChanged()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), HandleRequest(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, foreach()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate(), HandleRequest(), if()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, HandleRequest(), switch(), return(), GetMyKillReports

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), OnAction(), AcceptVisitor(), OnError(), ModifyValueByReactorRadiation(), Perpetuum.Modules

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, if(), CorporationHangarPayRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), PerpetuumException(), CharacterRename()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdminCommand(), commandMethod(), TryParseAdminCommand(), CommandDelegate(), IsAdmin(), Perpetuum.Services.Channels.ChatCommands

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), ChannelManager(), if(), DiscordIntegrationMessage(), foreach(), UpdateChannel()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToHomeAI(), Update(), ToAggressorAI(), FillModuleActivators(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetAllByCharacter(), GetCommon(), GetAllByDockingBase()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), AccountDelete(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetGroupInfos(), GetNodes(), Perpetuum.Services.TechTree, TechTreeInfoService

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onNext(), _onError(), _onCompleted(), Perpetuum.Reactive

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest(), if(), AccountUnban()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), return(), EntityAttributeFlags(), Perpetuum.ExportedTypes, HasFlag()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), foreach(), HandleRequest(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionStart()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), OnApplyingEffect(), CanApplyEffect(), AddProperty(), SetupEffect()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, ProfitingOwnerSelector, if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine, Visit()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), NewSeason(), NavigateToSeason(), LoadAsync(), catch(), OnPropertyChanged()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSRenameNode, HandleRequest()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), if(), foreach(), Perpetuum.Common, SettingsLoader()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), if(), MissionDeliver(), using()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, InitializeComponent(), if(), AutoMarketView(), OnFirstLoaded(), Perpetuum.AdminTool.Views

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), Perpetuum.Threading, fixed(), if(), Update()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateFromRecord(), CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackersRepository

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, CompareTo(), VisitLiquidLayer(), while(), VisitOreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, foreach(), if(), DbQuery(), ExecuteHelper(), Execute(), SetParameter()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneNpcFlockSet()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), ZoneItemShopList

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), HandleRequest(), ZoneForceDeconstruct, if(), Perpetuum.RequestHandlers.Zone

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetSourceZone(), SetTargetTeleport(), SetType(), TeleportDescriptionBuilder(), SetTargetZone()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), Delete(), cast(), FlockConfigurationRepository(), GetAll()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, WriteSuccessLog(), PerpetuumException(), if(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), MissionTargetInProgress()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Perpetuum.Data, Commit(), _onCommit(), InDoubt(), Prepare(), Rollback()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneCleanBlockingByDefinition(), if(), HandleRequest()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, TryCreate(), Factory, RegisterCreator(), Perpetuum, if()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), if(), ZoneGetZoneObjectDebugInfo()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, UpdatePlayerScores(), CheckInactivePlayers(), if(), PassiveHackingSAP(), CheckPlayersInRange(), foreach()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), GetByTargetDefinition()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), foreach(), CompositeLootGenerator(), GetInfos()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using(), TakeTransportAssignment(), TransportAssignmentTake

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInviteReply()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDecorSet

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Visit(), ProcessNpcThreats(), BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, using(), HandleRequest(), RobotTemplateDelete(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), PackagesView(), if()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, Perpetuum.RequestHandlers.Socials, if(), HandleRequest(), using()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator(), GenerateLoot()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Clear(), TryGetValue(), Perpetuum.Collections, ContainsKey(), CopyTo(), Contains()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, IsBetween(), ToString(), return(), FromDelta(), Perpetuum, GetHashCode()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone, foreach(), catch()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterGetProfiles(), HandleRequest(), foreach()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Create(), TryUseStrategy()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, GetByDefinition(), DefaultPropertyModifierReader, Perpetuum.Items, Init()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), AffectOutpostStability(), if()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceDelete()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineCalibrate()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteApplication

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), if(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCreate()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, HandleRequest(), for(), ZoneCopyGroundType(), Perpetuum.RequestHandlers

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), RobotEmpty

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, FindClosestWalkable()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), PerpetuumException(), CreateFromRecord(), SparkTeleportRepository(), if()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), Perpetuum.Deployers, CanDeploy(), if()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment, HandleRequest()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), HandleRequest(), Perpetuum.RequestHandlers.Channels, using()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), catch(), Perpetuum, LogExceptions()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), CreateBeam(), using(), Perpetuum.Modules.Terraforming, OnAction()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Perpetuum.StateMachines, Update(), ChangeState(), FiniteStateMachine

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, HandleRequest(), ZoneSOS(), Perpetuum.RequestHandlers, if()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, MaterialInfo, ItemInfo(), ToItem()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, MaterialHelper(), Perpetuum.Zones.Terrains.Materials, GetMaterialInfo(), LoadMaterials()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToString(), ToDictionary(), Perpetuum.Services.Social

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), IZoneManager, ZoneManager, Perpetuum.Zones, TryGetPlayer()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, Update(), if(), Delete(), Insert()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet, HandleRequest(), using()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Enter(), Update()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListAll(), foreach()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer, HandleRequest(), using()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerUpdated(), Perpetuum.Zones.Terrains, LayerAreaUpdated(), INotifyLayerUpdated

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), return(), PBSEnergyWell(), SaveToDb(), foreach()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetList

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), Perpetuum.EntityFramework, DefinitionConfig(), if()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Build(), ErrorPacketBuilder(), Perpetuum.Players, Packet()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), Update(), NullMovement, Perpetuum.Zones.Movements

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), AddProperty(), RemoteControlledUnit, Perpetuum.Zones.RemoteControl

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), HandleRemovedCacheItem(), Perpetuum, DateTimeOffset(), Clear()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), FindNextRoamingPosition(), RunTask()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CheckGlobalLimit(), CreateTargetItem(), ToDictionary(), Perpetuum.Services.ItemShop, RemoveFromContainer()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), ExtensionReader(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), if()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, GetNews, if(), HandleRequest()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, using(), Dock, HandleRequest()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetNote

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), ToString(), GetHashCode(), Perpetuum, FromLength()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToRetreatIndustrialDroneAI(), Update(), ToEscortIndustrialDroneAI()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction(), Visit_MissionTarget(), Visit_MissionStructureTarget()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, Perpetuum.RequestHandlers.Mails, MailDeleteFolder, using(), HandleRequest()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), CanUse(), GenxyException(), PerpetuumException(), switch()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, RegisteredPlayer(), AlarmSwitch(), OnPeriodOver(), foreach(), if()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration(), ToString(), PresenceConfiguration()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), Perpetuum.Groups.Corporations, ToDictionary(), VolunteerCEO

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, SendReimburseInfo(), PBSGetReimburseInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), if(), foreach(), AddLogEntry(), ContainerLogger()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), using(), HandleRequest()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks, if()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), HandleRequest(), ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), Factory(), GetOrAddCorporation(), switch(), Perpetuum.Groups.Corporations

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationCapsuleRecord(), Perpetuum.Items, Activate(), CalibrationProgramCapsule()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCountOnZone(), if()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), ProductionGetCPRGFromLine(), using(), Perpetuum.RequestHandlers.Production

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationRename()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), SetRobotTint

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Threat(), Multiply(), ToString()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCloseClick(), InitializeComponent(), ExportScriptWindow()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, CharacterIsOnline(), if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), if(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), MissionArtifactGenerator(), if()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionComponent(), ProductionDecalibration(), Init(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), ChangeModule(), Perpetuum.RequestHandlers, using()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, GetZoneInfo(), GetZoneConfigDictionary(), HandleRequest()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, GetHashCode(), ToString(), ToDictionary(), randomQuantity()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), Perpetuum.AdminTool, if(), OnStartup()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetValue(), GetAltitude(), Perpetuum.Zones.Terrains, IAltitudeLayer

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateUnits(), UpdateSessions(), MeasureUpdate(), foreach(), if()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), if(), GetLootItemBuilder(), RelicLootGenerator(), RelicLootItems()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), Perpetuum.RequestHandlers.Zone, PickRandom(), HandleRequest(), ZoneFillGroundTypeRandom

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), GetByPresence(), RandomFlockReader, Perpetuum.Zones.NpcSystem.Presences

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverMissionByRequest(), GenerateDeliveryHelpers(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverSingleMission(), PerpetuumException()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), switch(), Log(), Perpetuum.Log.Loggers

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, CompositeLogger(), Log(), foreach()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), if(), RealMaxSlotsPerCharacter(), ReprocessQuery(), Reprocessor()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, NullLootGenerator, GetInfos(), Generate(), Perpetuum.Services.Looting

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper(), foreach(), Perpetuum.Zones.Teleporting, GetStrongholdTargets()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ProximityProbeSetName()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), SignOut

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Activate(), GetTeleportDescriptions(), ToDictionary(), Perpetuum.Zones.Teleporting, AcceptVisitor()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems, Perpetuum.RequestHandlers

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), if(), CalculateValue()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), AddProperty(), TryGetMiningAmmoModifier(), CalculateValue(), Perpetuum.Modules

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), EPBonusEventService(), Dispose(), if(), Init()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations, using()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), if(), StandingList(), Perpetuum.RequestHandlers.Standings

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), catch(), ProcessManager(), StopProcess(), if()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, HandleRequest(), BaseSelect, Perpetuum.RequestHandlers, using()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, PBSSetEffect, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, lock(), OnRequipUnit(), ProcessDamage(), if(), DamageProcessor()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), HandleRequest(), PBSSetReinforceOffset, Perpetuum.RequestHandlers.Zone.PBS

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToDictionary(), ToString()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), Artifact()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI, TurretAI(), ToActiveAI()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, ProductionRefine(), HandleRequest(), using()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneSampleDecorEnvironment

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, using(), HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), TransactionLogEvent, Perpetuum.Common.Loggers.Transaction, Builder()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates, GateDeployer()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while(), RobotTemplateRelationRepository()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, if(), RelicsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), SetComponents(), if(), RandomCalibrationProgram(), foreach()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), DiscordIntegrationHandler(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), HandleMessage(), TryGetGameTimeMessage()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS, foreach(), HandleRequest(), GenerateTerritoryDictionary()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, Perpetuum.Zones.Terrains, IsValidPosition(), for(), if()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), ToString(), GetBlockingHeight(), CheckConsistency(), PlantRule()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), GetBeamByDefinition(), if(), Perpetuum.Zones.Beams

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), if(), LoadFromGenxy(), PopulatePicks(), RebuildSlots()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, GetTargetsByPosition(), if(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), AddProperty()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, TransferData(), if(), HandleRequest()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), FindSpawnPosition(), SpawnRift(), RiftManager(), PvpRiftSpawnPositionFinder()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, SetKeepAlive(), fixed(), catch()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, SetCredit(), GetCredit(), CharacterCreditService, Perpetuum.Accounting.Characters

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), catch(), SetDecor(), return(), if()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, if(), LimitedBoxContainer, Perpetuum.Containers, AcceptVisitor()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Update(), return(), Perpetuum.Services.RiftSystem.StrongholdRifts, if(), foreach()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, PBSBreakConnection, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, OnDead(), GetWinnerCorporationEid(), DestructionSAP(), if(), AppendTopScoresToPacket()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnStateChanged(), AcceptVisitor(), Perpetuum.Modules.EffectModules, CanApplyEffect(), OnAction()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinEntryDelete()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, if(), SentryTurretIdleAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterSearch, HandleRequest()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), EnableSelfTeleport(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Start(), Perpetuum.Threading.Process, if(), Stop()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockDelete(), using()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocess(), using()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), CachedTechTreeInfoService(), GetNodes()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnAmountChanged()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach(), CharacterNickHistory

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationMyStandings(), HandleRequest()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Update(), ToGatheringIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentUpdateBody, HandleRequest(), using()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), PlayerMoveChecker(), Dispose(), catch(), if()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, GetAll(), CachedRobotTemplateReader(), Init()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), Init(), OnConnectionCreated(), AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), IntrusionSAPSubmitItem, Perpetuum.RequestHandlers.Intrusion, using()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), TryInvokeCommand(), if(), WriteLogToDb(), ParseAdminCommand()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), ActiveEnergyState(), if(), EnergyStateFactory(), WarmUpenergyState()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, HandleRequest(), foreach(), catch(), Perpetuum.RequestHandlers

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters, if()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), if(), ToString(), int(), Perpetuum.Services.Sessions

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), GetIntrusionSiteInfo, HandleRequest()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), ToDictionary(), Perpetuum.Items.Templates, Create(), Build()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), IntrusionEnabler(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), PBSActiveObject(), PBSActiveObjectAction(), Perpetuum.Zones.PBS, OnUpdate()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, if(), toDictionary(), TrackedMail

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, if(), foreach(), AddPresence(), PresenceManager(), CreatePresence()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, DetectionModule(), AddProperty(), SetupEffect()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, SelectActiveRobot()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand(), HandleRequest()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, ITechTreeInfoService, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), WriteChar(), GenxyWriter(), for(), if()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, BuildConnectionString(), Perpetuum.AdminTool.Settings, if()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, Convert(), InverseBoolConverter, ConvertBack()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), ProductionInProgressHandler(), HandleRequest()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), using(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, GetOrThrow(), GetContainersWithItems(), Container

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, return(), DecreaseMedicineAmount(), if(), WallHealerDeployer(), InitMedicine()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneClearWalls

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), StackSelection

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneHealAllWalls, HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionCategoryList(), LoadExtensionCategories()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), ZoneItemShopBuy, Perpetuum.RequestHandlers.Zone, using()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, return(), Perpetuum.Data, while(), ToEnumerable()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, GetCredit(), ICharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, HandleRequest(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, if()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceStanding(), using()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), IN(), LoadCloneExtendedAsync(), for(), Perpetuum.AdminTool.NewItem

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), Perpetuum.RequestHandlers, foreach(), HandleRequest(), using()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), CorporationPayOut, using(), Perpetuum.RequestHandlers.Corporations

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Build(), if(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, DeleteArtifact(), InsertArtifact()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, Perpetuum.RequestHandlers, HandleRequest(), UpdateNews, using()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), if()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), Perpetuum.RequestHandlers, PollGet, if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, Perpetuum.RequestHandlers.Markets, MarketInsertStats, using(), HandleRequest()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionTest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, new(), if(), AutoMarketRepository(), while(), using()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, NpcMessage(), GetPlayerKiller(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), LoadAggregateInfos(), Perpetuum.RequestHandlers, GetAggregateFields()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, Kill(), IndustrialTurret(), EjectCargo(), if(), IsHostile()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, RobotTemplatesModule, Load(), CachedRobotTemplateReader()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ReturnToHomePosition(), Exit()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, if(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangInfo()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), LazyLookup(), Contains(), Perpetuum.Collections

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), Perpetuum.Zones.PBS, if(), Update()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CanDeploy(), PerpetuumException(), if(), CreateDeployableItem(), Perpetuum.Deployers

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), ZoneDecorLock

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, GetExtensionHistory(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionHistory()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, GoodiePackRedeem(), using(), HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier(), IPropertyModifierCollection

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), ToString(), Perpetuum.Services.ExtensionService, ExtensionInfo()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, MarketAveragePriceEntry(), if(), LoadAveragePrice()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, if(), PrintDebug(), IsInAssignment(), GetLootItems(), foreach()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), _converter(), Convert(), Perpetuum.Converters

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, IPresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, GetAll(), Get()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, RedeemableItemActivate()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), Perpetuum.Reactive, Dispose(), Observer, OnError()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarSetName

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), AddNews, HandleRequest(), Perpetuum.RequestHandlers

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), GetArtifacts()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetLayerByType(), GetMaterialLayer()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), if()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionMySitesLog

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): Guard.cs, Open.Nat.Utils, IsInRange(), IsNotNull(), IsTrue(), ArgumentNullException()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState(), CheckFieldTerminalRange(), CheckPvpState()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions, if()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, if()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, while(), Build(), IsPassable(), Generate()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), CorporationDeleteMyApplication, if(), Perpetuum.RequestHandlers.Corporations

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate, if(), HandleRequest()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, MassMailOpen, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach(), CharacterList()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, if()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, using(), HandleRequest()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Perpetuum.Zones.NpcSystem.AI, CompareTo(), GetHashCode(), Node()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, PBSNodeInfo, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MailOpen

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Visit(), Unpack(), Perpetuum.Items

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Update(), DoRefresh(), Perpetuum.Services

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStopFacility(), OnPBSStartFacility(), catch(), Perpetuum.Services.ProductionEngine.Facilities, using()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), Channel(), GetMember(), SendToAll(), if()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), INpcReinforcementsRepository

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), RequestStarterRobot, using()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, CorporationForceInfo, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), FieldEccmEffectGenerator(), AddProperty(), if()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotUpdate

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, foreach(), return(), HasAccess(), if(), CheckAllowedTypesForAddAndThrowIfFailed()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), foreach(), ZoneDisplayMissionRandomPoints()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), VisitGravelLayer(), LayerVisitor, MineralLayerVisitor

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), GangModule(), Perpetuum.Modules, AddProperty()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, foreach(), DoExtractMinerals(), CheckEnablerEffect(), DrillerModule(), if()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Perpetuum.Zones.Beams, Add(), Clear()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), foreach(), UnitPropertiesUpdatePacketBuilder()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, MarketStateRequestHandler(), Perpetuum.RequestHandlers.Markets, HandleRequest(), GetMarketState()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), CalculateValue(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector, SelectSpawnPosition(), Perpetuum.Units.DockingBases, Visit()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Factory(), Scanner()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), EntityFactory(), if(), Perpetuum.EntityFramework

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, ArtifactLoot(), Perpetuum.Zones.Artifacts, IArtifactLoot, GetLootItemBuilder()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AcceptVisitor(), OnAction(), OnError(), Perpetuum.Modules, AddProperty()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, TrainingRewardRepository(), TrainingReward()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToInactiveAI(), InactiveAI()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), DefaultSystemContainer, Create(), Perpetuum.Containers.SystemContainers

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, MissionAdminTake(), using(), HandleRequest()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetThis(), UpdateVisibility(), GetVisibleUnits(), if()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), InitStateMachine(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Perpetuum.Items, Gift(), Open()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, PerpetuumException(), Perpetuum.Items.Helpers, LoadItem(), if(), LoadItemOrThrow()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll(), HandleRequest()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear, HandleRequest(), using()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), Create(), RemoteControlledTurretBehavior()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo, HandleRequest(), if()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, if(), ApplyFilter(), CanRefresh(), foreach(), OnOrderTypeFilterChanged()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), AddSetMemberViewModel()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), GetRifts

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), AutoMarketStatisticsViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels, Translate()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, using()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), OnPresenceExpired(), if(), OnFlockRemoved(), InterzonePresence()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, if(), ValidateMissionObjectLocations(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, EpForActivityDailyLog, foreach(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), DelegateLogEventFormatter(), Perpetuum.Log.Formatters, _formater()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, Update(), DoGiveExtensionPointsToAccounts(), WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), ToSimpleDictionary(), MassMail, Perpetuum.Services.Mail

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, IsDefinitionDynamic(), OnInsertToDb()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Perpetuum.Zones.Artifacts, ToDictionary(), Artifact()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, ItemPriceHelper(), if(), PriceCalculator(), foreach(), Visit()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, WeatherEventListener(), WeatherMonitor(), _onNext()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, while(), LoadAllAsync(), NpcLootRepository()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, GetCharacterSocial(), Perpetuum.Services.Social, if()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, Perpetuum.Services.Seasons, OnCharacterLogin(), RecordActivity()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact(), IArtifactRepository

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, Initialize(), OnSummonSuccess(), NpcEgg

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultCreateItem

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), JumpAnywhere(), using()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarFolderSectionCreate(), HandleRequest()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, using(), HandleRequest(), PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), var(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy, while()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), GetWebResponse(), SoapClient(), if(), InvokeAsync()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnUpdated(), OnAreaUpdated(), Layer(), for()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), Modify(), Create(), switch(), if()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), HandleRequest(), Perpetuum.Host.Requests, IRequestHandler

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), LoadAggregateFieldsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadMembersAsync()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, if(), WriteLog(), AddWeight(), GetHashCode(), PBSConnection()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, switch(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), Create(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, CheckDockedState(), Perpetuum.Containers, switch(), Create(), IContainerAccessChecker

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, ProductionCancel(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), if(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), GetValueByPlantType(), switch(), Perpetuum.Modules.ModuleProperties

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, Get(), ICharacterExtensions

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Perpetuum.Collections.Spatial, Query(), foreach(), for()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxChange, using()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), Perpetuum.Items.Templates, ToDictionary(), OnBuild(), OnValidate()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailSend

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), UseItem(), TrainingKillSwitch, Perpetuum.Zones.Training

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), CorporationFittingPresetRepository(), GetAll()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), CheckSlope(), UpdateSlope(), for(), SlopeLayer()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, LoadAllAsync(), FlockSummary

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, Build(), GetWreckBeamType(), WreckBeamBuilder()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Account, ToDictionary(), Perpetuum.Accounting

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), FindContainerOrThrow(), FindContainer(), ZoneExtensions, Perpetuum.Zones

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindNextRoamingPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, GetTagger(), ITaggable, Perpetuum.Units, Tag()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), Perpetuum, IsNullOrEmpty(), if()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest(), IntrusionSiteSetEffectBonus

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Update(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), Perpetuum.Wallets, Wallet(), ToString(), GetBalance()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, if(), for(), ProcessCircleHardEdge(), using(), UpdateControlInfoWithinRange()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionResolveTest(), if()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), builder(), Build(), Perpetuum.Builders

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), Perpetuum.RequestHandlers, BaseGetInfo(), HandleRequest()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), GetOptionsByRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult(), RandomWalkableOnCircle()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), if(), Perpetuum.Services.Relay, Update()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG, HandleRequest(), using()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), CustomRiftConfig(), if(), GetById(), Destination()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, if(), RobotSetup(), Perpetuum.Robots, foreach()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, ConvertBack(), Convert()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, GetRandomPosition(), Ground(), Point(), GetCenter()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultAlliances(), GetStanding(), GetStandingForDefaultCorporations()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), Visit(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), using(), Init(), catch(), if()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Log(), Perpetuum.Log.Loggers, _logger(), DelegateLogger()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), With(), SetID(), Build(), FlockConfigurationBuilder()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), ValidateMessage(), return(), Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), return(), if(), GetNames(), ToEnumerable()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, Grid, CalculateGridSize(), Size()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, if(), Perpetuum.RequestHandlers.Zone, Visit(), UseItemVisitor()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), Perpetuum.Zones.Blobs, UpdateBlob(), IBlobHandler

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, OnPropertyChanged(), foreach(), TryAdd(), catch(), if()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), Perpetuum.Zones.Scanning.Modules, ItemScannerModule(), BuildScanResultPacket(), ScanItems()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, AddInvite(), Update(), GangInviteService(), if(), Start()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), HandleRequest(), TransportAssignmentSubmit, Perpetuum.RequestHandlers.TransportAssignments

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailUsedFolders

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, SendStateToClient(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, Perpetuum.RequestHandlers.Mails, HandleRequest(), using()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, foreach(), SparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), CorporationSetColor, using(), Perpetuum.RequestHandlers.Corporations

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), Activate()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure, HandleRequest()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), Perpetuum.Timers, GlobalTimer(), IsPassed()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Commands(), Perpetuum

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Init(), Perpetuum.Modules, if()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnCompleted(), Create(), OnDispose(), OnNext()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetThresholds(), Init(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), if(), Factory(), Perpetuum.Services.ProductionEngine

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, Perpetuum.Items.Templates, DeleteByID()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), Perpetuum.EntityFramework, OnPropertyChanging(), if()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, ProductionDecalibration(), DistortionMultiplier()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, DetectionStrengthProperty()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeList()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, LoadFromClone(), RobotTemplateRelationData()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo(), AddThreat()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), RawSqlChange(), Perpetuum.AdminTool.Editing

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, AccountEpForActivityHistory(), HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, AccountGetTransactionHistory(), HandleRequest()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), Open.Nat.Upnp, if()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), ZoneGetBuildings, Perpetuum.RequestHandlers.Zone

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), ContainerAccessChecker(), if(), CheckAccess()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, ICoreRecharger, RechargeCore()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), if()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, IArtifactScanner, Scan(), Perpetuum.Zones.Artifacts.Scanners

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocessQuery()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), ProductionResearchQuery(), Perpetuum.RequestHandlers.Production

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage(), ToXml()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, Update(), getWeatherState(), CreateUpdatePacket()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): MappingException.cs, GetObjectData(), ArgumentNullException(), Open.Nat.Exceptions, if()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), SetStartCore(), DoSummon(), if()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, ParentOf(), ContainsOrEquals(), Perpetuum.AdminTool.Entities

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, GenerateArtifacts(), NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), Perpetuum, ILoggerCache

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant(), IPlantHarvester

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), GetMyHighScores(), Perpetuum.RequestHandlers

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, GetResearchLevels(), HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetCorporation(), SetContainer()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), DoSelectNpcsFromPool(), if(), CreateAndAddFlock()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), GetByLevel(), return(), BuildConstructionAmmoLoot()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), InfoProperty(), Perpetuum.Items

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, Log(), ILogger

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), if(), Perpetuum.Zones.NpcSystem

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog(), HandleRequest()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), if(), OnRemoved(), foreach()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, ZoneRemoveObject(), HandleRequest()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, catch(), ICustomDictionary, Perpetuum, GetDictionary()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), Update(), Perpetuum.Timers, if()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, CanRefresh(), EconomyMoneySupplyViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, if(), ReturnToHomePosition(), WriteLog(), AttackCombatDroneAI()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), GetJoinChannelData(), foreach()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetSpecificPortMappingEntryRequestMessage()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Contains(), Diagonal()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelRemoveBan()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetExternalIPAddressResponseMessage(), if()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), ICharacterProfileRepository, Perpetuum.Accounting.Characters

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), Perpetuum.Zones, foreach()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), if(), Trade(), foreach()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), MarketGetState(), Perpetuum.RequestHandlers.Markets

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionReloadCache()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, HandleRequest(), TeleportList(), Perpetuum.RequestHandlers

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Extension(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), SendProgressToPlayer(), if()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), Perpetuum.Accounting.Characters, SetCharacter()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Build(), foreach(), Perpetuum.Zones.Scanning.Results, Create()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MissionsModule

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), MailList, Perpetuum.RequestHandlers.Mails

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery(), HandleRequest()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionGetInsurance, HandleRequest()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorAdd()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationInfo, HandleRequest()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialGetMyList

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, BindingProxy, CreateInstanceCore(), Perpetuum.AdminTool.Common

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), catch(), ArgumentOutOfRangeException(), TimeoutException()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Remove(), GetEnumerator(), LazyDictionary(), Add()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, if(), EconomyRepository(), using(), return()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, ToSql(), IPendingChange

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), ChangeApplier(), Perpetuum.AdminTool.Editing

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, EpForActivityLogEvent(), ToDictionary()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitLock(), BuildPacket()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, ToDictionary(), Perpetuum.Services.TechTree

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), IFinder, Perpetuum

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, switch(), GetArtifacts(), foreach()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, CorporationNameHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), if(), foreach(), FleeAI()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), if()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), NextRoundProduction(), Perpetuum.Services.ProductionEngine

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, IProductionDataAccess, GetDecalibration()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), StripPartRefKeys(), RawSqlChange(), Perpetuum.AdminTool.NewRobot

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), Perpetuum.Zones.Effects, ToDictionary()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ToDictionary(), ConvertTo(), CorporationApplication(), GetAllByCorporation()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), UpdatePoints(), Perpetuum.Services.TechTree, GetAvailablePoints()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters, HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), StandingHistory()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionComponentsList()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, using(), PerpetuumException(), HandleRequest()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, if(), ContainerHelper(), GetWithItems(), GetFromStructure()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), AllianceRoleHistory, Perpetuum.RequestHandlers

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), HandleRequest(), using(), Perpetuum.RequestHandlers.TechTree

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Markets

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, if(), GetCallStack()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), EntityEnvironmentDescription()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGInfo(), HandleRequest()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), OnIsLoadingChanged(), catch()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, Visit(), IEntityVisitor

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), ExplosionRadiusProperty(), AddProperty(), if()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, GetEnumerator(), foreach(), if(), NotOfTypeHolder()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), Exit(), AnonymousState(), Update()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, StandingLogEntry, ToDictionary()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinList(), HandleRequest()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, ToString(), Cell()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), catch(), Perpetuum.Services.MissionEngine, TestOne()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, CharacterTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, HandleRequest(), Perpetuum.RequestHandlers

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, ToDictionary(), Perpetuum.Services.Insurance

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), IRandomFlockReader

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, PinToString(), Perpetuum.Services.Looting, Roll()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, CompareTo(), AddIndustrialValue(), return()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, TransferToConnections(), AddToDictionary(), ICorePumpHandler

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), ConsumeAmmo(), Perpetuum.Zones.PBS, if()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, ItemSupply(), if(), foreach(), GetSuppliedItem()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), catch(), TryAdd(), OnPropertyChanged()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): Turret.cs, LockHostile(), Turret(), IsHostile(), if()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), foreach(), if(), GetCalibrationDefault()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), if(), foreach(), ProductionDataAccess()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), if(), RobotTemplateRelationData()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMultiQuery()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, IntrusionsModule

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), NormalRoamingPathFinder(), Node(), return()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxTargetingRangeProperty()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), Node(), if(), catch()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), ToDictionary(), Perpetuum.Services.MarketEngine

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, if(), SetupEffect(), CreateAndConfigureRcu()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, CreateHighScoreFromRecord(), SendHighScoreToPlayer(), if(), HighScore()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), ZonePBSTest, Perpetuum.RequestHandlers.Zone

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), for(), foreach(), if()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), Perpetuum.Zones, GetAlliedTurretsByPlayers(), foreach()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Perpetuum.Services.Sparks, CreateSparkFromRecord(), Get(), foreach()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceQuery()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Update(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, IRequest, Perpetuum.Host.Requests

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), if(), SendWelcomeMail(), SendMail()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), InformAffectedCharacters(), if(), GiveExtensionPointsToAccounts()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, for(), CollectEnvironmentFromPosition(), if(), ZoneEnvironmentHandler()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), ToString(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelTalk()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, Update(), CleanUpPayingCustomersService

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), SignIn(), Perpetuum.RequestHandlers

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), CharacterGetNote, Perpetuum.RequestHandlers.Characters

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), AddRobotTemplateMergeAsync(), AddChassisBonusAsync(), if()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Get(), Contains(), ISessionManager, Perpetuum.Services.Sessions

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), if(), SetupEffect()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), GetHashCode(), if(), Perpetuum

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, QuadTreeItem(), Remove()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadAllPackagesAsync(), LoadSeasonUsageAsync()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, ITrainingRewardRepository, GetAllRewards()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), WriteLog(), AttackHostile(), ToInactiveAI()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), NotImplementedException(), GetNextPresence(), for()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, IArgument, Check()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), if(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), using(), if(), NewItemRepository()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), catch(), SetStatus(), if()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), Perpetuum.Zones.Beams, BeamPacketBuilder()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), LoadAccount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentContainerInfo, HandleRequest()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage, HandleRequest()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketSetState()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCount()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayOpen()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeInfo()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, HandleRequest(), ProductionRepairQuery(), Perpetuum.RequestHandlers.Production

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), GetExpiredVolunteers(), VolunteerCEOService(), SendVolunteerStatusToMembers()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailSend

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, HandleRequest(), Perpetuum.RequestHandlers

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), foreach(), if()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), if(), CombatDrone(), IsHostile()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), OnValidate(), OnBuild(), Perpetuum.Items.Templates

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, Create(), _onRollback(), _onCompleted(), AnonymousEnlistmentNotification()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Perpetuum.Log, Format()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, using(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, Terrain, GetMaterialLayer(), GetLayerByType()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), IIDGenerator, Perpetuum.IDGenerators

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators, foreach()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnTargetScanned(), OnAction(), if()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), Perpetuum.RequestHandlers.Characters, HandleRequest(), _characterFactory()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, Perpetuum.Zones.PBS, HandlePBSEvent()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest, switch()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo, HandleRequest()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig(), HandleRequest()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages, ToString()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnRepair(), OnAction(), if()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, SiegeHackModule(), OnAction()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), GetSpawnPosition(), IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionServerInfo()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), Perpetuum.Items.Templates, if(), OnBuild()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockNew()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportQueryWorldChannels

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, if(), foreach()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, DefaultLogEventFormatter, switch(), Format()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), MineralExtractor(), for(), if()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), OnUpdating(), Perpetuum.Zones.Terrains, if()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), EntityEnvironmentDescription, Perpetuum.Zones.Environments

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, CorporationApply(), HandleRequest()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), RemoteControlledDroneBehavior(), NeutralBehavior(), Behavior()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), OnPropertyChanged(), TotalOut(), foreach()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, GetTargets(), NoxEffect, Perpetuum.Zones.Effects

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, if(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed(), SendUpdateToOwner()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), Perpetuum.Threading, _dispose()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), Perpetuum.Modules, AddProperty(), OnAction()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRefineQuery(), HandleRequest()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, ToDictionary(), Perpetuum.Services.Sparks

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, return(), if()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), SetWithAbsoluteExpiration(), Set(), if()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationAlias()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, CombineHashCodes(), return()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Perpetuum.Units, Build()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), PerpetuumException()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, ChannelBan(), HandleRequest()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), ReloadStandingForCharacter()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), ChannelSetPassword(), Perpetuum.RequestHandlers.Channels

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), ExtensionLearntList, Perpetuum.RequestHandlers.Extensions

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest_old(), using(), HandleRequest()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, foreach(), if(), DrawEntriesOnBitmap(), DrawAllTargetsOnZone()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, NewsCategory(), HandleRequest()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), GetOrThrow(), Robot, Perpetuum.Robots

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), GetAll(), DeleteById(), CreateRobotFittingPresetFromRecord()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, OnGathererMaterial(), foreach(), using(), GenerateHeat()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningCycleTimeModifierProperty(), if(), MiningAmmoModifier(), MiningAmmo()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), GetNode(), Open.Nat.Upnp

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), AccountCreditHandler(), ProcessCreditQueue(), if()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Log(), BufferedLogger(), Perpetuum.Log.Loggers, Dispose()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), OreLayer()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Update(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), if(), OnApplyingEffect(), EffectModule()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), AlarmStart

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentListContent

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), Perpetuum, return()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, HandleRequest(), Perpetuum.RequestHandlers

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, CharacterRemoveFromCache, HandleRequest()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), ToDictionary(), GetCapacityInfo(), if()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitReader

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetMyInfo

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoSet()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ServerInfoGet()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, CharacterForceDeselect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterDeselect()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketTaxLogList

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultAlliances()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository, GetZoneEffects()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), catch()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), PerpetuumException(), GetAll(), if()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, CalculateValue(), GeoScannerAmmo(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), DefaultItemPropertyModifiers(), Perpetuum.Items

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), ExtensionGetPointParameters(), Perpetuum.RequestHandlers.Extensions

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), ComputeDeleteChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), BuildRoots(), Perpetuum.AdminTool.Entities, if()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), catch(), if(), Perpetuum.Data

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Activate(), Paint()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, GetZone(), ContainsZone(), foreach(), if()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ItemTradeInfoBuilder, ToDictionary(), Perpetuum.Services.Trading

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, RelayClose(), HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), CleanExpiredThreats(), foreach(), lock()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), MissionArtifactReader()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), Perpetuum.Zones.PBS, NodeAttackedEventArgs()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), ItemDeployerHelper(), Perpetuum.Deployers

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, if(), ItemTemplate(), OnBuild(), OnValidate()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Perpetuum, Remove()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, GetRandom(), Perpetuum.Collections, Add()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), EPBoost, Perpetuum.Items

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetGenericPortMappingEntry()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, foreach(), ArtifactLootItems(), GenerateLoot()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), if(), foreach(), WriteMiningLogToSql()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), Start(), Perpetuum.Zones.Movements, foreach()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, GetAllByPresence(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Update(), Factory(), Perpetuum.Zones.Terrains

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), ProxyBuilder(), Perpetuum.Builders

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), Perpetuum.Zones.Terrains, ILayerAction

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), EndMassProduction(), return(), if()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), foreach(), if(), WriteHarvestLogToSql()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, EffectsModule

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), ChannelTypesModule, Perpetuum.Bootstrapper.Modules

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, Perpetuum.EntityFramework, IEntityFactory

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), if(), Equals()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), WebberModule(), OnError()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), if(), SteamListAccounts()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Perpetuum.Items, Dispose()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), PerpetuumException(), ExtensionResetCharacter()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), ReprocessSessionMember(), foreach()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnRift(), StrongholdRiftManager(), SpawnAll()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, AddProperty(), if(), ConfirmRetreat()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), Perpetuum.Services.ExtensionService, if()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), if(), catch()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), PersistentArtifactGenerator(), ArtifactSpawnRate()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), if(), AddProperty()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), OnIsLoadingChanged(), foreach()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): Wallet.cs, OnBalanceUpdating(), if(), SetBalance()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, if(), foreach(), catch()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), if(), OnPropertyChanged()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), foreach(), if()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), while(), ChassisBonusRow()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline, HandleRequest()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SetAmmo(), SendAmmoUpdatePacketToPlayer()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), RefreshAvailableMaterials(), if()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), NPCCheckCondition

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, if(), Equals(), CellCoord()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), RoamingState(), if()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), CorePumpHandler(), if()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), Hostile(), OnThreatUpdated()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), if(), OnEffectRemoved()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), VisitTerrainLock(), LockPacketBuilder()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), OnDebugLOS(), IsInLineOfSight()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, if(), WallBuilderModule(), ForceGrowWall()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), if(), SensorJammerEventArgs()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), SetupEffect(), ApplyEffectToTargets()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), Update(), TimedProcess()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, if(), GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), ToString(), Equals()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, ExcavatorModule(), SetupEffect()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, Build(), foreach()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), if(), PerpetuumException()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), WriteLog()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, foreach(), CustomDictionary(), if()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), if(), AddEffectModifier()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), foreach(), ExtensionRemoveLevel()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Perpetuum.Groups.Gangs, Build()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), if(), CreateAccountFromRecord()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, CorporationHandler(), ArgumentOutOfRangeException(), if()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), MineralScanResultBuilder(), for()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, if(), BaseReown(), ReownDefaultStructure()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, AcceptVisitor(), if()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), while(), for()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), PerpetuumException(), CharacterSelect()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), Coin(), CreateUniversalCoin()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, CreateExtensionPointsIncreasedMessage(), Perpetuum.Services.ExtensionService

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), foreach(), if()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), RobotTemplateUpdate(), PerpetuumException()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), ToAggressorAI(), StationaryIdleAI()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, ToDictionary(), CorporationDescription, Perpetuum.Groups.Corporations

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), Select(), CorporationData()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Info(), Log()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), switch(), if()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, CoreRecharger, NullCoreRecharger

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Equals(), Perpetuum.Zones.RemoteControl

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, Perpetuum.AdminTool.Entities, AggregateFieldInfo

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), OnUnitVisibilityUpdated(), if()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), IsPassed(), action()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), ToHumanTimeString(), if()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, for(), if(), RandomWalkableAroundPositionFinder()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), TranslationStore(), if()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), if(), PBSReactor()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), EscortIndustrialDroneAI(), if()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, OnPropertyChanged(), ToString(), DynamicProperty()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), if(), Add()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), CheckDeploymentAndThrow(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), if(), ToString()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), EnvironmentalEffectHandler(), if()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), TechTreeUnlock(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), UpdateStatus(), if()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), RiftsModule, Perpetuum.Bootstrapper.Modules

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): SessionID.cs, New(), SessionID(), Equals()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), TimeRange(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), BarrierInfo(), CalculateBarrier()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), QueueSave(), OnPropertyChanged()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), ContainerFinder(), if()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), foreach(), if()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitOreLayer(), VisitLayer()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), if(), OnFlushing()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners, if()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), CreateDeployableItem(), Perpetuum.Zones.Teleporting

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), if(), HybridRobotBuilder()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), action(), OnCompleted()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), MissionFilter(), if()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), ActiveAI(), foreach()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), GenxyString(), Equals()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), _chatLoggerFactory(), GetChatLogger()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Perpetuum.Zones.Movements, Update()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2520 - "Entity (Community 2520)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Visibility.cs, Perpetuum.Zones

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, GridDistricts.cs, Perpetuum.Collections.Spatial

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): RelayState.cs, RelayState.cs, Perpetuum.Services.Relay

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2417 - "Entity (Community 2417)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelNotify.cs, ChannelNotify.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2416 - "Entity (Community 2416)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEventType.cs, PBSEventType.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, Perpetuum.ExportedTypes, CategoryFlags.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ArtifactType.cs, ArtifactType.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): LockType.cs, Perpetuum.Zones.Locking, LockType.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, Open.Nat.Enums, ProtocolType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs, Perpetuum.Accounting

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs, MineralExtractionType.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, Perpetuum.Common.Loggers.Transaction, TransactionType.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2697 - "File (Community 2697)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

