# Graph Report - src  (2026-08-13)

## Summary
- 20469 nodes · 34564 edges · 2700 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `LootItemRepository` - 3 edges
2. `TrashItems` - 3 edges
3. `RelocateItems` - 3 edges
4. `ListContainer` - 3 edges
5. `UnstackAmount` - 3 edges
6. `EquipmentSetRepository` - 3 edges
7. `PackItems` - 3 edges
8. `RemoveModule` - 3 edges
9. `ILootItemRepository` - 3 edges
10. `UnpackItems` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ShutdownCancel(), Shutdown(), GiveItem(), GetWeather(), RemoveFromChannel(), RelayOpen(), ListRelics() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnPropertyChanged(), OnEquipChange(), OnRemovedFromZone(), OnPropertyChanging(), OnUpdated(), OnUpdate() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedItems(), AddParticipant(), AddToSelectedArtifacts(), AddToSelectedMinerals(), AddToSelectedLocations(), CollectCPRGDefinitionsFromItems(), CollectCompletedTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckLearnedExtension(), AddToWallet(), AddExtensionPointsBoostAndLog(), CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNickAndThrowIfFailed(), CompareTo(), CleanGameRelatedData() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnUnitBroadcastPacket(), OnTileChanged(), OnCellChanged(), OnBroadcastPacket(), OnAggression(), OnEnterZone(), OnDead() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, SubmitItemRandomTarget(), SpawnItemRandomTarget(), SetTargetPosition_RandomTarget(), TryCopyQuantityFromPrimaryLink(), ToDictionary(), TryCopyDefinitionFromPrimaryLinkedTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, cache_addOrUpdateMember(), AddMember(), CanSetTaxRate(), cache_removeMember(), CorporationLoggerFactory(), CheckMaxMemberCountAndThrowIfFailed() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Remove(), ReleaseLootContainer(), ResetOwner(), SendPacketToLooters(), SendLootListToPlayer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, CanHandleMissionEvent(), AlarmSwitchZoneTarget(), DrillMineralEventInfo(), CreateSubmitItemEventInfo(), FindArtifactEventInfo(), DropLootFromSecondaryDefinition() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), Area(), DateTime(), GenxyReader(), for(), ParseArea() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AddExtensionPoints(), AccountTransactionLogEvent(), CalculateBoostedExtensionPoint(), AddExtensionPointWithBoosting(), EpForActivityLogEvent(), CalculateCurrentEp() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, Perpetuum.Zones, OnReceived(), OnWeatherUpdated(), SendTerrainData(), SendBeamIfVisible(), ResetLogoutTimer(), Stop() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, CreateTargetFromConfigRecord(), ArgumentOutOfRangeException(), DrillMineralRandomTarget(), DrillMineralMissionTarget(), FindArtifactRandomTarget(), FindArtifactMissionTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, OnUpdate(), OnSAPTimeOut(), OnSAPTakeOver(), AcceptVisitor(), ApplyEffect(), AppendSiteInfoToPacket(), GetDockingRightsStabilityLimit() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, SelectRandomMissionStructure(), SearchForMinimalAmountOfStructures(), SearchForPossibleSpots(), Perpetuum.Services.MissionEngine.MissionTargets, MissionTargetInProgressFactory(), LookUpSecondaryDefinitionOrSelectItem(), LookupPrimaryDefinitionOrSetFromPools() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, ValidatePBSNodePlacing(), SendBaseDestroyed(), SendPBSDockingBaseCreatedToProduction(), Perpetuum.Zones.PBS, ValidatePBSDockingBasePlacement(), ValidateExpiringPBSDockingBasePlacement(), UpdateWeightToSql() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, EnqueueNextRoundProduction(), CheckTargetDefinitionAndThrowIfFailed(), CalculateEp(), while(), Perpetuum.Services.ProductionEngine, IsUpdateRunning(), LineStartInMill() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, using(), TryGetInvite(), Update(), Stop(), RemoveInvite(), LoadCorporationMembersWithAnyRole() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, return(), ProcessInfo(), RealMaxSlotsPerCharacter(), GetProductionLevel(), GetMaterialExtensionBonus(), GetPointExtensionBonus() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ScanMineral(), AdvanceTarget_Research(), AdvanceTarget_ScanContainer(), AdvanceTarget_ReachPosition(), AdvanceTarget_MassProduce(), AdvanceTarget_LootItem(), AdvanceTarget_LockUnit() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, OnUpdate(), OnUnitPropertyChanged(), OnUnitDamageTaken(), GoOfflineOnReinforce(), IncreaseReinforceCounter(), if() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, LookUpGrindAmount(), IsTargetSelectionValid(), ListMissionTypes(), catch(), CreateLocationsDictionary(), CreateLocationInfo(), GetBonusMultiplierDictionary() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_RND_research(), Visit_MissionTarget_rnd_point(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_use_switch() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, PrepareItemForSale(), Perpetuum.Services.MarketEngine, PerpetuumException(), IsVisible(), IsOnTrainingZone(), IsOnGammaZone(), GetRealMarketFee() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnLoadFromDb(), OnDockingBaseDeployed(), OnEnterZone(), OnInsertToDb(), IsOnGammaZone(), if() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, CheckCore(), catch(), CheckAmmo(), Update(), using(), Finish() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, ToCellCoord(), SqrDistance3D(), RotateCWWithTurns(), RotateAroundOrigo(), Rotate90CW(), Rotate90CCW(), IsValid() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, GetContainer(), FullArmorRepair(), FullCoreRecharge(), VisitRobotComponents(), UseItem(), VisitModules(), EmptyRobot() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, TrySnapToPeviousMissionStructureTarget(), SpawnTargets(), SumRewardsFromTargets(), SubtractFetchItemsFromComponents(), ScaleTargets(), ResolveLinksOnAllTargets(), return() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnProcessOutputRawData(), OnReceived(), OnDisconnected(), HandleRequest(), ForceQuit(), HandleLocalRequest() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, WriteLog(), ToDictionary(), Visit(), PBSConnectionHandler(), OnConnectionCreated(), OnConnectionDeleted() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, foreach(), for(), DeliverTierReward(), Translate(), SendObjectiveCompleteMail(), SendTierUnlockMail() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, DrawMissionTargetLog(), DrawMissionByLevels(), DrawLayers(), CreatePlayersMap(), CreateNPCMap(), CreatePlantsMap(), CreateMissionTargetsMap() (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, UpdatePositionByStructureEid(), while(), UpdatePositionById(), ToString(), SetPositionComponents(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionTargets (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, IsInRangeOf3D(), if(), IsInDockingRange(), IsDockingAllowed(), GetOwnerRefundMultiplier(), GetItemShop() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (31): Mill.cs, OnDeleteFromDb(), Mill, OnRemoveFromGame(), GetMaterialExtensionBonus(), GetAdditiveComponentForTime(), GetFacilityInfo(), GetLinesList() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, AddAssistThreat(), AcceptVisitor(), CanAddThreatTo(), CalculateCombatRange(), CalculateMaxCombatRange(), OnDamageTaken(), LookingForMiningTargets() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetCalibrationTemplateDefinition(), DeleteById(), ExtractCalibrationProgram(), Factory(), DecreaseRounds(), CountLinesForCharacter(), CreateCalibratedLine() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, TryActivate(), UseItem(), Perpetuum.Services.RiftSystem, OnEnterZone(), OnUpdate(), Rift() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, AddLeaderboardReward(), AddActivityRate(), GetObjectives(), GetClaimedTierIds(), GetLeaderboardRewards(), GetCurrentPoints(), MarkObjectiveBonusAwarded() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InitStabilityListener(), InformPlayersOnZone(), InformAllPlayers(), if(), InsertProductionLog(), InsertIntrusionEffectLog(), InsertIntrusionLog() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadString(), ReadLong(), ReadPosition(), ReadInt(), AppendBool(), AppendDouble(), AppendObject() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, PBSProductionFacilityNode(), OnUpdateToDb(), OnUpdate(), CollectProductionLevel(), AcceptVisitor(), ActiveEnergyState() (+21 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, Perpetuum.Services.ProductionEngine.Facilities, MyMissionLocationId(), OnLoadFromDb(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), GetStandingOfOwnerToCharacter(), GetStandingPoints() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, while(), Update(), ValidateLock(), ProcessNewLocks(), OnLockStateChanged(), Perpetuum.Zones.Locking (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ScanUnitMissionTarget(), SpawnItemMissionTarget(), SubmitItemMissionTarget(), HarvestPlantMissionTarget(), FetchItemMissionTarget(), FindArtifactMissionTarget() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, ManualDeliverTransportAssignment(), GetTransportStorageEid(), GetRunningTransportAssignmentWrapperEids(), GetRunningTransportAssignmentsByBaseEid(), TryDeliverPossibleTransportAssignments(), WHERE(), GetRunningTransportAssignments() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetAllByDefinition(), foreach(), Get(), GetAll(), UpdateQuantity(), values() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, AcceptVisitor(), ProximityDeviceBase(), Perpetuum.Zones.ProximityProbes, OnUpdateToDb(), OnUpdate(), IsRegistered(), Init() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TakeOver(), TryCollectCoreConsumption(), ForceDailyOffset(), CheckAccessAndThrowIfFailed(), FeedWithItems(), IPBSObject (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleClientUpdate(), catch(), Disconnect(), HandleAuth(), PerpetuumException(), LogoutRequest(), OnStopped() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, AdvanceBonusInGang(), AddToFinishedMissions(), WasProgress(), StartAsync(), switch(), foreach() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, Create(), DeleteVote(), catch(), CanSetVoteTopic(), AddRecruitedMember(), CanDeleteVote(), PayOut() (+19 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Container.cs, ToDictionary(), SetLogging(), SetItemName(), SelectDamagedItems(), RemoveItemFromTree(), RemoveItemByDefinition(), RemoveChild() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinEntries(), GetBulletin(), foreach(), PerpetuumException(), Perpetuum.Groups.Corporations, InsertEntry() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertPositionArray(), ConvertPosition(), ConvertPoint(), ConvertNumber(), ConvertColor(), ConvertArea(), ConvertByteArray() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, LeaveAllChannels(), GetPublicChannels(), JoinChannel(), KickOrBan(), GetChannelsByMember(), GetChannelNameByDiscordId(), GetBannedCharacters() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, StartPrototype(), ReturnReservedItems(), return(), Prototyper, RemoveStorage(), RealMaxSlotsPerCharacter() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RegisterCharacterToDocument(), OnCorporationLeave(), OnDocumentTransfer(), Perpetuum.Groups.Corporations, GetRegistered(), GetDocumentConfig() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCurrentDockingBase(), GetCurrentZone(), GetCorporation(), GetCacheKey(), Equals(), Get(), GetWallet() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Zone.cs, Perpetuum.Zones, OnUnitDead(), OnUnitUpdated(), Start(), RemoveUnit(), SetGang(), Zone() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): SAP.cs, IsHostileFor(), IncrementScore(), IntrusionCorporationScore(), RemovePlayerInfo(), RemoveFromZone(), Perpetuum.Zones.Intrusion, OnUpdate() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, LoadReservedItems(), HasAccess(), InsertProductionInProgess(), IProductionInProgressRepository, CalculateDurationSeconds(), TryWithdrawCredit(), ToString() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, SpawnPortal(), SendMessage(), return(), OnDamageTaken(), NpcBossInfo(), if() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromPrimaryLink(), TryCopyQuantityFromSecondaryLink(), while(), ScaleNpcAmount(), ProcessMyQuantity(), PerpetuumException(), ScaleMineralAmount() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, GetFullTree(), AddManyChild(), ClearChildren(), EnlistTransaction(), TryAcceptVisitor(), OnDeleteFromDb(), LoadParentEntity() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, AddObjectiveRow(), ApplyTimeText(), Back(), AddTierRow(), OnCurrentStepChanged(), Next(), Finish() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, SeasonDetailViewModel(), return(), SaveGeneral(), RemoveTier(), Perpetuum.AdminTool.ViewModels, OnSelectedTabIndexChanged(), OnObjectivePropertyChanged() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, RunningMissionList(), StartMission(), TryCreateMission(), RunningMissionsCount(), CollectRunningGangMissions(), DecreaseBonus(), Initialize() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, ToDictionary(), Perpetuum.Zones.PBS, OnUpdate(), OnRemovedFromZone(), OnUpdateToDb(), OnOnlineStatusChanged() (+16 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, switch(), Stop(), Start(), SetSpeedLow(), SetSpeedHigh(), ProcessPlants() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, FindNewAttackPosition(), BuildPath(), Enter(), EjectCargo(), RunModules(), IsValidAttackPosition() (+16 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, GenerateMissionSpots(), if(), InitPoints(), IsAnySpotWithin(), FillEllipseOnPoint(), CleanUpOneSpot() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, CurrentTargetsByType(), AnyTargetForEventInfo(), Factory(), MissionUpdateOnTileChange(), Perpetuum.Services.MissionEngine, SignalParticipationByLocking(), ResetMissionHandler() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, IsValidAttackPosition(), InitSelector(), IsAttackable(), IsLockValidTarget(), FillModuleActivators(), Enter(), BuildCombatModuleActivators() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnState(), Update(), if(), FindSpawnPosition(), foreach(), GetAllMembers() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, GetDamageBuilder(), GetCleanDamages(), GenerateHeat(), DoDamageToPosition(), WeaponModule(), VisitTerrainLock() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVote(), EvaluateVote(), DeleteVote(), GetMyOpenVotes(), cast(), IVoteHandler (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, SetPassword(), Perpetuum.Services.Channels, PinnedAnnouncement(), SetMemberRole(), UnBan(), Talk() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, AcceptVisitor(), GetSlotFlagMask(), GetModule(), GetPropertyModifier(), GetOrThrow(), MakeSlotFree(), IsUsedSlot() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CheckAccessAndThrowIfFailed(), CollectHangarRent(), CollectHangarRentAsync(), catch(), switch(), ReloadItems(), SetLogging() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, OnDeleteFromDb(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), MoveItemsToStorage(), ResearchQuery(), RemoveStorage(), RealMaxSlotsPerCharacter() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, catch(), HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades(), GetTrainingMarketEid(), HandleGetAveragePriceByMarket(), InsertAveragePrice() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, UnsubscribeLayerUpdatedEvents(), TerrainUpdateInfo(), switch(), TerrainUpdateMonitor(), TileUpdateInfo(), OnAreaUpdated() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, Perpetuum.Modules, OnError(), OnAction(), OnUpdateProperty(), UpdateRelatedProperties(), GetBeamType(), GenerateHeat() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, RemoveAll(), SendEmptyCorporationInsuranceList(), select(), IsPrivateInsured(), InsuranceList(), InsuranceInfoRecordToDictionary(), IsItemInsuredByCharacter() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, AddToRunningProductions(), AddFacilityToCache(), if(), foreach(), ForceEndProduction(), GetFacility(), RemoveFacilityFromCache() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), CreateActiveEnergyState(), ApplyEffect(), catch(), CollectCoreConsumption(), ToDictionary(), Perpetuum.Zones.PBS.EffectNodes (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, OnUpdated(), SetValue(), OnExpired(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNode(), InitValus() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): Player.cs, SendError(), SetCombatState(), SaveCombatLog(), switch(), foreach(), ApplySyndicateAreaEffect(), DockToBase() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, PBSObjectHelper(), OnSave(), OnUpdate(), OnUnitDamageTaken(), IsNodeOrphaned(), GetUpdateDictionary(), Init() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, if(), GetPeriodicMissions(), InitArtifactInfos(), InitGeoscanDocuments(), CheckSuccessAndFailMissions(), ChechBranchingMissionTargets(), switch() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetLockedEpByAccount(), GetActiveCharactersCount(), GetEPData(), GetEpForActivityHistory(), LogTransaction(), IAccountManager (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, UpdateNatureCube(), updater(), while(), UpdateAreaFromPacket(), PutPlant(), GetRandomIslandPosition(), Perpetuum.Zones.Terrains (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), AddEquipmentSetMembersAsync(), AddActivityRatesAsync(), AddPackageItemsMergeAsync(), AddLeaderboardRewardsAsync(), AddEquipmentSetThresholdsAsync() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, ActiveRawCoreState(), ActiveCoreUserNodeState(), WarmUpRawCoreState(), WarmUpCoreUserNodeState(), Init(), ICoreUseHandler, IEnergyState (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EquipmentSetRepository(), EconomyRepository(), EconomyMoneySupplyRepository(), EconomySinkRepository(), EconomyInsuranceRepository(), ClearChanges(), AutoMarketRepository() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, PerpetuumException(), Init(), GetRewardMultiplierByLevel(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_submit_item() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickCalibrationCategory_Click(), PickCategoryChassis_Click(), PickAttributeMain_Click(), PickCalibrationAttribute_Click(), PickAttributeHead_Click(), PickAttributeLeg_Click() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, catch(), AddNewMissionInProgress(), CacheRunningMissions(), AdministrateNewMission(), if(), foreach(), GetOrAddBonusCollector() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SendPacketToWitnessPlayers(), IsPlayer(), KillAll(), Perpetuum.Units, TryGetConstructionRadius(), IsCoreFull(), GetMiniDebugInfo() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): Item.cs, AddProperty(), AcceptVisitor(), OnPropertyChanged(), GetPropertyModifier(), Item, Initialize(), UpdateRelatedProperties() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), ToEscortCombatDroneAI(), SelectPrimaryTarget(), foreach(), FindNewAttackPosition(), FindNewAttackPositionAsync() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): Channel.cs, IsOnline(), foreach(), Equals(), CreateNotificationMessage(), CheckRoleAndThrowIfFailed(), SendMemberOnlineStateToAll(), RemoveMember() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, IsLocked(), GetSecondaryLocks(), InitLockHander(), IsInLockingRange(), GetLock(), AddLock() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, RenumberDisplayOrders(), ReadMissionInProgressByGuid(), UpdateMissionStructure(), using(), FindMissionOwnerByGuid(), ArgumentOutOfRangeException(), catch() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, AcceptVisitor(), CreateWarmUpEnergyState(), DoExplosion(), CreateActiveEnergyState(), ModifyConstructionLevel(), HandlePBSEvent(), GetDebugInfo() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, TakeCollateral(), return(), SendDeliveryMessage(), SendCommandWithTransportAssignmentsAndContainer(), PerpetuumException(), PayCollateralToPrincipal(), Perpetuum.Services.MissionEngine.TransportAssignments (+12 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, Factory(), CanSetRole(), CompareGang(), CanKick(), ToString(), Perpetuum.Groups.Gangs (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, DateTime(), ISteamManager, HasSteamApp(), GetSteamIdAsString(), if(), SteamEncryptedAppTicket_BUserOwnsAppInTicket() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnEnterZone(), OnDead(), IsGoodHighwayTarget(), OnConnectionCreated(), OnConnectionDeleted(), AcceptVisitor(), GetOutgoingLiveSegments() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, GetGenericMappingAsync(), GetExternalIPAsync(), if(), GetSpecificMappingAsync(), UpnpNatDevice(), while() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, UpdateProperty(), using(), ConsumeAmmo(), CalculateEp(), AddProperty(), catch() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, if(), GetMarketOrdersCount(), GetMarketOrdersInfo(), GetMaxReactorPlasmaPrice(), RemoveItemsByCategoryFlags(), RemoveAll() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, SendClientMessageOnComplete(), using(), DoChange(), CheckFieldTerminalRange(), CheckPvpState(), CheckPlayerState() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, BandwidthHandler(), AddDebugInfoToDictionary(), GetRemoteChannelByUnit(), foreach(), GetRemoteChannel(), GetRemoteChannelByEid() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, HaveAllEnablerExtensions(), CheckEnablerExtensionsAndThrowIfFailed(), GetCharacter(), foreach(), GetOwnerAsCharacter(), Perpetuum.Items (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendLootListToLooters(), PutLoots(), PinCodePacketBuilder(), SendPacketToLooters(), FieldContainer() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, DropLootToZoneFromBaseItems(), CollectConditions(), CheckZoneForDeployment(), DoTerraformProtectionForEgg(), CheckRangeToOtherBases(), if(), GetCapsuleDefinitionByPBSObjectDefinition() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, GetBlockInfo(), GetPlantInfo(), GetPlantTypeCountFromRange(), GetNewPlantRule(), Equals(), DamageWallOnTile(), Commit() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToCharacters(), SendToAccount(), SendToCharacter(), SendToAll(), SendToOnlineCharacters(), while() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): Mission.cs, RandomMission(), ToDictionary(), ToString(), Init(), GetMissionAverageSeconds(), GetPossibleSuccessorMissionIds(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnStrategy(), TryReApplyDespawnEffect(), UnitDespawnerCanApplyEffect(), UnitDespawnHelper(), ApplyDespawnEffect(), ToString() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, RemoveNode(), OnNodeUpdated(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), AcceptVisitor(), OnNodeDecrease(), MineralNode() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, foreach(), AddTechTreeAsync(), AddTechTreeNodePricesAsync(), ExportAsync(), while(), Perpetuum.AdminTool.Export (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, for(), BuildChatAnnouncement(), BuildTopicFromState(), Abbreviate(), UpdateState(), SapStateAnnouncer() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, UpdatePlayerState(), using(), transaction(), SendRemovalMessage(), StrongholdPlayerStateManager(), SendMessage() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Perpetuum, Max(), Normalize(), Min(), ToByte(), SplitIntoChunks(), RotateRight() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), ILootItemRepository, GetByDefinition(), Get() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipant(), Build(), AddParticipants(), WithSapDefinition(), WithSapEntityID(), WithWinnerCorp() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, GetAttachedDisplayOrderForContainer(), CanHandleMissionEvent(), DropLootFromSecondaryDefinition(), AddToDictionary(), AttachToNpc(), IsZoneOrPositionValid(), GetAttachedDisplayOrderForNpc() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, AppendAllLines(), FileSystem(), CreateDirectory(), CreatePath(), Exists(), ReadAllBytes() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, GetRandom(), foreach(), AddConfigs(), GetId(), OnPresenceExpired(), Init() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, ToGatheringIndustrialDroneAI(), ToAggressorAI(), RunModules(), ToEscortIndustrialDroneAI(), return(), GetPrimaryTerrainLock() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, extraInfoBuilder(), FromRequest(), Factory(), BuildData(), ToAll(), SetExtraInfo(), Send() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, BuildRobotItems(), BuildPartItems(), SeedTranslations(), OnCloneSourceChanged(), SaveAsync(), Perpetuum.AdminTool.ViewModels, OnCloneLegChanged() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, IsHealthOnMaximum(), HealPlant(), if(), GetHealthRatio(), SetGroundType(), Perpetuum.Zones.Terrains.Materials.Plants (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, AdvanceBonus(), ToString(), SendUpdateToClient(), ToDictionary(), Timeout(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), UpdateVisibility(), Tag(), Perpetuum.Zones.NpcSystem, ShouldFlee(), return(), OnDead() (+10 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CalculateAllRewards(), CalculateFinalReward(), CalculateEstimation(), MissionRewardCalculator(), Init(), if() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Perpetuum.Zones.NpcSystem.AI, for(), HasScreeningFriendly(), IsValidSupportPosition(), HasLineOfSight(), RunModules(), SelectSupportTarget() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, using(), LogRandomItemCreated(), Perpetuum.RequestHandlers, UseLotteryItem(), LogOpen(), HandlePaint() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): Market.cs, GetTaxChangeLogger(), ForceInsertAveragePrice(), BuyOrderFulfilledToCharacter(), GetDockingBase(), FiniteVendorBuyOrderTakesTheItem(), SeasonActivityEvent(), PayOutToSeller() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, CreateLootItemFromRecord(), Add(), LootItemRepository, if(), LootItem() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, InsertComponentToSql(), FindResearchKitDefinitionByLevel(), GetComponentAmountFromSql(), DeleteComponentFromSql(), SearchForAvailableComponents(), ProductionLogInsert(), ReserveComponents_noSQL() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): Container.cs, AddLogEntry(), AddItem(), CreateAndAddItem(), catch(), using(), return(), RemoveItem() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetDockingBase(), GetAdditiveComponent(), GetFacilityInfo(), GetMaterialExtensionBonus(), QueryPrices(), GetRepairRatio() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CloseAllChannels(), AcceptVisitor(), AddProperty(), GetSpawnPosition(), if(), HasFreeBandwidthFor() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Load(), Insert(), IEntityRepository, GetName(), LoadTree(), Perpetuum.EntityFramework (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, MeansImplicitUseAttribute(), HtmlElementAttributesAttribute(), HtmlAttributeValueAttribute(), LocalizationRequiredAttribute(), UsedImplicitlyAttribute(), Perpetuum (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, AStarFinder(), Perpetuum.PathFinders, while(), ToString(), Node(), GetNeighbors() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TryAddNew(), RemoveRow(), OpenNewItemDialogAsync(), Perpetuum.AdminTool.ViewModels, OpenNewRobotDialogAsync(), OnSelectedCategoryNodeChanged(), MatchesFilter() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, TryDoOperationAndCheckAffectedBySlope(), TerraformingOperation(), TerraformingOperationVisitor, tileAction(), CalculateSlopeByAltitude(), CalculateBufferOffset(), ProduceDirection() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ToActiveState(), ToWarmUpState(), WarmUpCycleWork(), WriteLog(), GetCoreDemand(), DelayedStartState(), CoreUseHandler() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreateMissionMapByLevels(), CreateAndSave(), CreateAltitudeBitmap(), DrawPassableInGreen(), CreatePlantMap(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), UpdateValidUntil(), SetRegistration(), Rent(), ReadBody(), SetBody(), OnCreateTerraformProject() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetHealth(), SetRepackaged(), SetQuantity(), SetDamaged(), Create() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, OnFlockRemoved(), OnFlockAdded(), OnFlockAllMembersDead(), if(), ResetDynamicDespawnTimer(), OnUpdate() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcPresenceExpired(), if(), MissionStartFromFieldTerminal(), MissionProcessor(), catch() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, DrillMineralEventInfo(), CalculateEp(), ConsumeAmmo(), catch(), CreateBeam(), switch(), using() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, GetIntrusionLootInfos(), GetFlockLootInfos(), CreateNpcLootInfoFromRecord(), foreach(), LootService, LoadNpcLootInfosFromDb() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): Flock.cs, for(), FlockFactory(), switch(), SpawnAllMembers(), SpawnOriginSelector(), RemoveAllMembersFromZone(), ToString() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, WriteAllLines(), ReadAllLines(), Perpetuum.IO, MoveFile(), ReadAllBytes(), GetFiles() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, if(), catch(), EjectCargo(), foreach(), OnUpdate(), OnBeforeRemovedFromZone() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, IsHostileFor(), if(), IsFriendly(), IsHostile(), OnUpdate(), OnAggression() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, Perpetuum, NextLong(), NextString(), NextTimeSpan(), using(), NextFloat() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Update(), Perpetuum.Zones.PBS.EffectNodes, WriteLog(), OnUpdate(), OnConnectionDeleted(), if() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_drill_mineral(), Init(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget(), Visit_MissionTarget_RND_lock_unit(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_kill_definition() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetItemName(), SetAllowDelete(), PerpetuumException(), SetRandomName(), VolumeWrapperContainer, Perpetuum.Containers, IsDeleteAllowed() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Factory(), Cancel(), if(), GetBaseEid(), GetMarket(), GetValidModifyInfo() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Perpetuum.Zones, PlayerTimeout(), GetHashCode(), if(), Equals(), CleanValidSessions() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableSpots(), CountSelectableByType(), CreateFromSpot(), GetTerminalSpotsFromZone(), GetMissionSpotsFromUnitsOnZone(), GetAmountByType(), GetStaticObjectsFromZone() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, SpawnPlants(), NatureCube(), SetPlantInfo(), SetBlockInfo(), RenewMaterial(), ValidateTile(), if() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, GetNextRelicType(), for(), FindRelicPosition(), foreach(), RollNextSpawnTime(), Perpetuum.Services.Relics.RelicManagers (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, if(), foreach(), for(), GenerateHeat(), while(), Perpetuum.Modules (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, OreNpcSpawner(), GetNextWave(), GetHomePos(), if(), foreach(), ExpireWave() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ToPrintableXml(), return(), ReadAsMany(), string(), WhenAny(), LogWarn(), LogError() (+8 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, catch(), OnSelectedRowChanged(), FlocksViewModel(), OnRowPropertyChanged(), OnFilterTextChanged(), MatchesFilter(), SuggestNextPresenceId() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), CheckDeploymentAndThrow(), AddProperty(), ApplyEffect(), ApplyFieldEffect() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, Clamp(), AllowExtras(), AllowAscii(), return(), Perpetuum, RemoveComment() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetRelicInfo(), BuildAndAddToZone(), GetLifeSpan(), GetPosition(), OnUpdate(), IsAlive(), isLifeSpanExpired() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, FlushInsertList(), catch(), EnqueSuccesLogInfo(), InsertChunk(), foreach(), if() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, AddUserUnit(), AddDefaultUnit(), AddUnit(), RemoveDefaultUnit(), IZoneUnitService, if() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, if(), for(), foreach(), Perpetuum.Zones.NpcSystem.Presences, OnFlockAllMembersDead(), OnFlockAdded() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteInteger(), WriteEscapedString(), WriteFloatBytes(), WriteDecimal(), writeAction(), Perpetuum.GenXY, Dispose() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, AddPBSBase(), if(), GetFacilityAndCheckDocking(), RemovePBSBase(), ProductionManager(), Perpetuum.Services.ProductionEngine (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, AppendTarget(), AppendByte(), AppendInt(), AppendLong(), Perpetuum.Zones, CombatLogPacket() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnDeleteClick(), catch(), InitializeComponent(), if(), while(), Perpetuum.AdminTool.Views (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, BlobEmissionRadiusProperty(), BlobEmissionProperty(), BlobEmissionModulatorModule(), AddProperty(), AcceptVisitor(), OnAction() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, CheckDeploymentAndThrow(), ApplyTeleportCooldownEffect(), AcceptVisitor(), ApplyEffect(), OnEnterZone(), if() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Init(), GetByEid(), GetAll(), GetEnablerAndRequiredExtensions(), Get(), EntityDefaultReader() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): Gate.cs, UseItem(), Save(), Rename(), ToDictionary(), Perpetuum.Zones.Gates, OnEnterZone(), OnDamageTaken() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CheckState(), CheckMessage(), CheckReinforcements(), GetHomePos(), GetActiveReinforcments(), FindSpawnPosition() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, GetLayerTypes(), for(), Any(), return(), if(), LayerTypeFlags() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, GetRandomWeather(), for(), GetNextWeather(), GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Services.Weather (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ReloadAsync(), OnIsLoadingChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, ValidateGenxy(), Save(), RobotTemplatesViewModel() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), foreach(), if(), BuildTreeFromList(), Delete(), LoadFieldsAsync() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, for(), CalculateSlopeByAltitude(), CheckOneTileBySlope(), AreaTestProgramCodeSourceMethod(), Perpetuum.RequestHandlers.Zone, HandleRequest_real(), lock() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), exceptionFactory(), Equals(), ArgumentOutOfRangeException(), Perpetuum, ThrowIfError() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, DeleteAndInform(), DeleteAllSparkTeleports(), CreateSparkTeleport(), GetCostFromSparkTeleports(), Get(), GetCommon() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ProcessExpiredEffects(), GetEffectsByCategory(), GetEffectsByType(), Perpetuum.Zones.Effects, RemoveEffectsByType(), RemoveEffectsByCategory(), AddEffect() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, ConvertCharacterWizardSparkIdToSpark(), DeactivateSpark(), GetSpark(), GetActiveSparkId(), PerpetuumException(), IsSparkUnlocked(), GetUnlockedSparkData() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithRadius(), WithPropertyModifiers(), WithDurationModifier(), WithCorporationEid(), WithCorePerTick(), WithToken(), WithTargetSelector() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadEquipmentSetsAsync(), LoadActivityRatesAsync(), LoadActiveLast7DaysAsync(), LoadAllSeasonsAsync(), LoadAvgPointsPerDayAsync(), LoadTodaysDailyObjectivesAsync(), Perpetuum.AdminTool.Seasons (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Start(), Stop(), Update(), RollNextSpawnTime(), IsValidPos(), MakeRelic(), Perpetuum.Services.Relics (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpsertActivityRate(), Perpetuum.AdminTool.Seasons, BuildUpdateTier(), BuildUpdateObjective(), BuildUpdateLeaderboardReward(), BuildInsertTier(), BuildInsertObjective() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, HandleMessage(), GetNpcName(), GetNpcDef(), GetStateMessage(), UpdateState(), Strip(), Perpetuum.Services.EventServices.EventProcessors (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, foreach(), catch(), CanRecalculate(), EconomyInsuranceViewModel(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged() (+7 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): Egg.cs, Egg(), ClearSummoners(), OnUpdate(), Perpetuum.Zones.Eggs, EndProgressBar(), Validate(), StartProgressBar() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalationInfo, GetByPresence(), foreach(), EscalatingFlocksReader, EscalatingPresenceFlockSelector(), Init() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnPresenceExpired(), OnWaveSpawn(), LoadFlocks(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, CreateAndAddFlock(), ClearFlocks() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, return(), GetOrThrow(), DefaultAlliance, GetByCorporation(), GetCharacterMembers(), Create() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, CreateStandingInfoFromRecord(), DeleteNeutralStandings(), foreach(), GetAll(), Delete(), StandingRepository (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveThreshold(), RemoveMember(), RenameSet(), Perpetuum.AdminTool.ViewModels, LoadSetDetailAsync(), OnSelectedSetChanged(), EquipmentSetsViewModel() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonAddRate(), Perpetuum.Services.Channels.ChatCommands, SeasonAddLeaderboard(), SeasonAddObjective(), SeasonActivate(), SeasonStatus(), var() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnSelectedRowChanged(), MatchesFilter(), NpcLootViewModel(), OnFilterTextChanged(), OnRowPropertyChanged(), SuggestNextDefinition(), ReloadAsync() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), ToDictionary(), SendInfoToCharacter(), GetPublicContainer(), GenerateName(), GetFieldTerminalInfo() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetPosition(), CreateRelicSpawnInfoFromRecord(), GetAll(), RelicSpawnInfoReader(), RelicSpawnInfoRepository(), Perpetuum.Services.Relics (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnProcessNode(), FindPathAsync(), OnPathFinderDebug(), GetHashCode(), FindPath(), return() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), if(), OnApplyEffect(), OnEffectChanged(), Init(), WarmUpEnergyState(), SaveToDb() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, InsertDecorSql(), DrawDecorEnvironment(), DeleteDecor(), DecorObjectsToDictionary(), DeleteDecorSql(), IDecorHandler (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, InsertOrThrow(), GetAll(), MineralScanResultRepository(), Get(), if(), values() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnDataContextChanged(), OnLanguagesChanged(), InitializeComponent(), OnAddLanguageClick(), OnAddKeyClick(), TranslationsView(), OnSaveClick() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), ObjectiveCompletionRow(), public(), INSERT(), LeaderboardEntryRow() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, IsInRangeOfBaseOrTeleports(), Generate(), FindStartPosition(), GenerateNoise(), CreateMineralNode(), NormalizeNoise(), IsValid() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectRemoved(), ZoneEffectHandler(), Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), CanApplyEffect(), AddEffect() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, RobotTemplateRelationsViewModel(), ResolveEntityName(), ReloadAsync(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, ResolveTemplateName(), OnSelectedRowChanged() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, CreateGang(), ChangeLeader(), RemoveMember(), PerpetuumException(), Perpetuum.Groups.Gangs, SetRole() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, TerraformMultiModule(), GetTerraformingOperation(), BlurTerraformingOperation(), ConsumeAmmo(), CreateBeam(), SimpleTileTerraformingOperation() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), SetTargetRange(), SetListable(), UseTimeout(), SetSourceRange(), SetLandingSpot() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, IsAtScreenTarget(), IsValidCoverPosition(), Point(), FindScreenPath(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), ToHomeAI() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): Area.cs, GetHashCode(), AddBorder(), ContainsInInnerCircle(), FromRectangle(), ForEachXY(), Position(), GetRandomPosition() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, TryGetStanding(), ReloadStandingForCharacter(), Remove(), StandingInfo(), ToDictionary(), Init(), CreateStandingsHolder() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, RelicInfo(), SetPosition(), ToDictionary(), Perpetuum.Services.Relics, GetLevel(), GetEP() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, LoadUnit(), LoadUnitOrThrow(), GetPublicCorporationHangarStorage(), GetTrainingDockingBase(), GetStationService(), GetProductionFacilities() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, EntityDefault(), CalculateVolume(), if(), Get(), GetByEid(), GetOrThrow() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, switch(), GetDockingBase(), DefaultCorporation(), GetBySchool(), AddMember(), AddNewCharacter() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, AcceptVisitor(), GravelRepository(), foreach(), GravelLayer(), GetAll(), GravelConfiguration() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, Perpetuum.Services.Relay, RedeemableItem(), RedeemPackBySelection(), LoadRedeemableItemById(), SetRedeemed(), ListGoodiePacks(), GetGoodiePacks() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, Perpetuum.AdminTool.ViewModels, ModuleData, OnChassisDefinitionChanged(), OnLegDefinitionChanged(), OnHeadDefinitionChanged(), SerializeSlots(), while() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), AddProperty(), CalculateCleanDamages(), Perpetuum.Modules.Weapons, if(), GetPropertyModifier() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Init(), foreach(), GetSummonerPlayer(), if(), DynamicPoolPresence(), for() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, HasMembers(), Get(), GetAllChannelNamesByCharacter(), GetAllByCharacter(), Delete(), Insert() (+6 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetChildrenCount(), GetChildByDefinition(), CreateEntityFromRecord(), Update(), GetName(), LoadRawTree(), Insert() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), SetLoots(), SetAlive(), IRelic, Perpetuum.Services.Relics, IsAlive() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), SpreadDecorChanges(), SpreadDecorDelete(), SampleDecorEnvironment(), UpdateDecorSql(), foreach() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, RemoveMissionInProgress(), NofRunningMissions(), Reset(), Perpetuum.Services.MissionEngine.AdministratorObjects, AddMissionInProgress(), MissionInProgressCollector (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Update(), NullMineralNodeRepository, GetAll(), foreach(), Insert() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Factory(), CreateRewardItems(), CharacterWizardInfo(), DoTeleport(), HardcodedLookUp(), switch() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, LookingForHostiles(), AddThreat(), foreach(), CallingForHelp(), if(), UpdatePseudoThreats(), RemovePseudoThreat() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), UpdateProperty(), Perpetuum.Zones.Scanning.Modules, OnAction(), MiningProbeAccuracy(), AddEffectModifier() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, ToWorldPosition(), ILayerFileIO, IsTerrainConditionsMatchInRange(), Perpetuum.Zones, IsValidPosition(), FindWalkableArea(), DoAoeDamage() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, Decrease(), AddOverheatEffect(), if(), switch(), RemoveAllOverheatEffects(), OverheatHandler() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnError(), OnNext(), OnCompleted(), OnSubscribe(), Observable, if() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, IncrementPlayerScore(), GenerateSpecimenProcessingItemList(), AppendTopScoresToPacket(), GetItemInfo(), AppendPlayerTopScoresToPacket(), UpdateProgess(), SubmitItem() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, Perpetuum.RequestHandlers.Zone.Containers, while(), if(), InRange(), CheckPvpState(), CheckActiveModules() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, if(), OnAction(), AddProperty(), foreach(), ItemPropertyModifier(), SetupEffect() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadTradeListAsync(), LoadOrdersAsync(), LoadGatherBreakdownAsync(), LoadDerivedMaterialsAsync(), LoadNicFlowAsync(), LoadPricingTraceAsync(), LoadConfigAsync() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Start(), ProcessLayerActions(), lock(), RunAction(), Perpetuum.Zones.Terrains.Materials.Minerals, Update() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadCorporationInfo(), IsAllianceDefault(), GetPureCorpsByAlliance(), LoadAllianceRaces(), LoadAll(), GetPureCorporationFromAllianceByPostFix(), GetAllianceName() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, catch(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, OnRowPropertyChanged(), OnSelectedRowChanged(), PresencesViewModel(), ResolveSpawnName() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, using(), SwitchZoneDegrade(), ZoneSetTilesControl(), CheckRequiredArgLength(), ChatCommand(), catch(), if() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, nameof(), foreach(), LoadCloneAsync(), Cancel(), InitializeAsync(), CanSave(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, using(), Perpetuum.Services.Sessions, switch(), Remove(), Start(), OnSessionDisconnected(), OnConnectionAccepted() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, PackagesViewModel(), Perpetuum.AdminTool.ViewModels, RemoveItem(), SaveNewPackage(), NewPackage(), DeletePackage(), LoadSelectedDetailAsync() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsCategory(), IsCategoryExists(), Perpetuum, IsAny(), IsUniqueCategoryFlags(), foreach() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, DeleteMail(), catch(), OpenMail(), ListFolder(), NewMassMailCount(), if() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): Position.cs, Position(), while(), TotalDistance2D(), Equals(), DirectionTo(), IsWithinRangeOf2D(), GetUlongHashCode() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, GetNextWave(), HandleMessage(), NpcSpawnEventHandler(), OnPresenceExpired(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, FindSpawnPosition(), CheckState() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllianceEidByFractionString(), AllianceNameOrNickTaken(), foreach(), AllianceRoleHistory(), switch(), IsAnyRole() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, QueueSaveBasketItem(), OnIsLoadingChanged(), foreach(), Perpetuum.AdminTool.ViewModels, if(), RemoveBasketItem() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, NatDiscoverer, foreach(), NatDeviceNotFoundException(), if(), DiscoverDevicesAsync(), ReleaseAll() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, switch(), PerpetuumBootstrapper, Perpetuum.Bootstrapper, SteamManager(), Start(), using(), WaitForStop() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, IsBetterThanOther(), CalibrationProgram(), if(), AcceptVisitor(), CheckTargetForForgeAndThrowIfFailed(), ToString() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, if(), Discover(), CloseUdpClients(), catch(), foreach(), AnalyseReceivedResponse() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), StartShutdown(), SendToAll(), SendStateToAll(), Shutdown(), Perpetuum.Host (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, foreach(), if(), Perpetuum.Services.MissionEngine, Start(), switch(), DoBeams() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.15
Nodes (13): Area.cs, Area(), Contains(), Clamp(), Slice(), for(), Intersect(), if() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), InitializeComponent(), if(), Close(), PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, Update(), UpdateGrid(), UpdateHolderCell(), TerrainUpdateNotifier(), if(), ForceUpdateGrids() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, if(), EconomyMarketHealthRepository(), while(), var(), Perpetuum.AdminTool.Economy, LoadMarketDataAsync() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, Perpetuum.Zones, for(), foreach(), if(), CreateSingleBeamToPositions(), CreateBeams() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, fixed(), CreatePacket(), Dispose(), ReceiveCallback(), OnProcessOutputRawData(), OnProcessOutputPacketData(), Perpetuum.Network (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, CreateRefineResult(), SpawnRequiredComponentsAdmin(), ToString(), ToDictionary(), UpdateUsedComponents(), SearchForAvailableComponents(), Perpetuum.Services.ProductionEngine (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetPosition(), GetPassablePositionFromDb(), FixZ(), CreateArea(), Perpetuum.Zones, GetZ() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), IsInAlarmSwitchRange(), OnUpdate(), GetUseResult(), Use(), catch() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, if(), OnShowFlocksClick(), OnRemoveClick(), OnSaveClick(), OnReloadClick(), OnAddClick() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerCycleTime(), CreateDeployableItem(), WallHealer, Perpetuum.Zones.PlantTools, OnEnterZone(), Initialize(), HealWallsInRadius() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, TakeSnapshot(), Perpetuum.Services.Economy, Start(), Init(), Stop(), EconomySnapshotService (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, FindSpawnPosition(), CheckTimer(), SetSpawnDelay(), IsValidSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, RunTask(), NextWaveReady() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, if(), HandleRequest(), ChangeAmmo(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToString(), ClearFlocks(), AddDebugInfoToDictionary(), RemoveFlock(), OnFlockNpcCreated(), FlockFactory() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ITargetSelectionValidator, IsTargetSelectionValid(), if(), LoadAllValidators(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TwoPointIslandValidator() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), RelocateItems, if(), HandleRequest(), Perpetuum.RequestHandlers (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, foreach(), GetUnitsWithinRange2D(), Perpetuum.Units, IsDetected(), GetVisibleUnits(), IsInRangeOf3D(), IsVisible() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, for(), NotImplementedException(), HasActivePresence(), GetAllActivePresences(), if(), GetNextPresence() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Ammo, AcceptVisitor(), ModifyFalloff(), GetParentRobot(), GetParentModule(), if() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Deserialize(), IServerInfoManager, SaveServerInfoToDb(), Perpetuum.Services.Relay, PostCurrentServerInfoToWebService(), if() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), ToDictionary(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), AcceptVisitor(), Perpetuum.Zones.PBS.ProductionNodes, GetLevelIncrease() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, HandleRequest(), if(), Perpetuum.RequestHandlers (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), if(), ProductionInProgress(), ProductionInProgressRepository(), PauseProduction(), ToDictionary(), switch() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Connect(), ClientConnection(), SendHandshake(), Send(), OnReceived(), SendAsync() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), ReloadItems(), OnLoadFromDb(), if(), Perpetuum.Groups.Corporations, CreateCorporateHangarFolder() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Grid(), GetCell(), GetCellCoordIndex(), GetCells(), foreach(), while() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddEntityInfo(), if(), GetEntityDefaults(), catch(), Build(), HandleRequest() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetDestinations(), GetDestination(), foreach(), Perpetuum.Services.RiftSystem, IN(), ICustomRiftConfigReader, IsExcluded() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, PerpetuumException(), using(), GetConstructionRadius(), CheckDefinitionRelatedConditionsOrThrow(), catch(), OnDead(), OnSummonSuccess() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByRaceID(), FilterByMissionLevel(), if(), Perpetuum.Items.Templates, GetRelatedTemplateOrDefault(), GetRandomDummyDecoyOthers() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, ICorporationMessageSender, SendToCharacters(), Perpetuum, SendToAll(), SendToCharacter(), SendToAccount() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, EnqueuePlayer(), catch(), Update(), ProcessQueueAsync(), Perpetuum.Zones, foreach(), ProcessQueue() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), Push(), OnStateChanged(), if(), Pop() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), OnArmorChanged(), Perpetuum.Units, if(), return(), SetFlag() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, IsAllProbesVisible(), OnDeviceDead(), OnUnitsFound(), ReloadRegistration(), SendDeviceCreated(), GetProbeInfo(), GetMaxRegisteredCount() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithType(), WithBulletTime(), WithState(), WithTarget(), WithSource(), WithSlot(), WithVisibility() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, FromRecord(), CheckStanding(), ToString(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionStandingRequirement() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), using(), DeleteMail(), DeleteFolder(), Perpetuum.Services.Mail, MoveToFolder(), ListUsedFolders() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendBeamIfVisible(), IZoneSession, Perpetuum.Zones, ResetLogoutTimer(), SendBeam(), CancelLogout() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByCategoryFlags(), GetAll(), GetDefinitionsByCategoryFlag(), GetByEid(), GetByName(), Exists() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionIDByName(), GetExtensionByName(), GetExtensionByID(), Extension(), Perpetuum.Services.ExtensionService, GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), RemoveEffect(), if(), CanApplyEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, switch(), SendBitmapFinished(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry, FromRecord(), DrawOneCategory() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, UnregisterMapping(), ReleaseSessionMappings(), if(), Open.Nat, ReleaseAll(), RegisterMapping(), GetExternalIPAsync() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToString(), ToDictionary(), IsRelated(), ItemProperty(), Perpetuum.Items, ToDebugString() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, Perpetuum.AdminTool.Economy, LoadTop10Async(), LoadTop10CorpAsync(), LoadTotalNicAsync(), LoadSnapshotsAsync(), while() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, DeleteFromDb(), DebugDictionary(), return(), InsertToDb(), GetDisplayType(), Perpetuum.Zones.PBS.Connections, GetAsUnit() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, ToString(), while(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), IsRoamingPosition(), FindSpawnPosition(), FindNextRoamingPosition() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, AddOrUpdateIndustrialTargetWithValue(), ToDebugString(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, foreach(), if() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), return(), ReadAll(), MineralConfiguration, Perpetuum.Zones.Terrains.Materials.Minerals, MineralConfigurationReader (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), while(), return(), GetNonDiagonalNeighbours(), Perpetuum, OffsetInDirection(), IsInRange() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitBlurTerraformingOperation(), Update(), Point(), using(), switch(), FeedbackTypeSelector, Factory() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithAllDamageTypes(), Perpetuum.Modules.Weapons, CalculateDamages(), CalculatePlantDamages(), Build(), Damage(), WithDamages() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, Refine(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), RealMaxSlotsPerCharacter(), GetMaterialExtensionBonus(), GetFacilityInfo() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, AcceptVisitor(), ToDictionary(), PublicCorporationHangarStorage(), Perpetuum.Containers, GetParentDockingBase(), GetCorporationHangarRentInfo() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckFieldTerminalRange(), if(), CheckPvpState(), CheckContainerType(), HandleRequest(), using() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper(), NetworkMapVisibility(), if(), OnSave(), Init(), DockingBaseMapVisibility() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), Stop(), return(), InitRelayManager(), ReleaseAllUpnp(), Map(), InitGame() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendBeamIfVisible(), ResetLogoutTimer(), Perpetuum.Zones, SendBeam(), NullZoneSession, CancelLogout() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, IsDetected(), AcceptVisitor(), HasCommandBotPrimaryLock(), UpdateVisibility(), Perpetuum.Zones.RemoteControl, OnAggression(), IsHostilePlayer() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, JoinMember(), DisbandGang(), GetGang(), IGangManager, GetGangByMember(), ChangeLeader() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildDeleteSet(), BuildDeleteMember(), Perpetuum.AdminTool.EquipmentSets, BuildRenameSet(), BuildInsertSet() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, return(), GetOrThrow(), Perpetuum.Groups.Corporations, GetProximityProbeEids(), GetMaximumProbeAmount(), Get() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, Perpetuum.Services.MissionEngine.Missions, GetConfigMissionsByCategoryAndLevel(), MissionAgent(), if(), Init(), CollectMyMissions() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), GetTeleportColumns(), GetBuildingsDictionaryForCharacter(), GetStaticUnits(), IsUnitWithCategoryInRange(), GetUnits(), IsOverlappingWithCategory() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), default(), DataRecordStepper(), Contains(), RecordToDictionary(), Perpetuum.Data, IsDBNull() (+4 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetForZone(), Perpetuum.Services.RiftSystem, ZoneRiftConfig(), GetMaxRifts(), GetMaxLevel(), GetZoneConfig() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlob(), UpdateBlobLevel(), Update(), Perpetuum.Zones.Blobs, if(), CalculateValue() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), Perpetuum.Services.Relics, OutpostRelicManager(), GetNextRelicType(), for(), MakeRelic() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnAddClick(), if(), InitializeComponent(), FlocksView(), OnSaveClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Log(), MemberJoin(), ChannelLoggerFactory(), IChannelLogger, if(), MemberLeft() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, IsPointWithinRange(), Factory(), GetLiveHighwaySegments(), HighwaySegmentInfo, BoundingArea(), SubmitMore(), using() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, if(), GetLineOfSight(), CreateBeam(), HandleOffensivePVPCheck(), AddProperty(), SendModuleStateToPlayer(), SendModuleErrorToPlayer() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, ToCompositeProcess(), ToAsync(), TimedProcess(), Perpetuum.Threading.Process, if(), CompositeProcess() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), Perpetuum.Zones.PBS.ArmorRepairers, OnEnterZone(), GetDebugInfo(), PostCoreSubtract(), OnUpdate(), GetChargeAmount() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), ToAggressorAI(), FillModuleActivators(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ShouldStopFleeing(), ComputeRetreatDistance() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetMostHatedOrClosest(), TargetClosest(), GetStrategy(), primaryLockSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatTargetSelectionStrategy(), TargetRandom() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Subscribe(), OnSubscribe(), foreach(), Clear(), if(), BeamService() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToArea(), ToString(), while(), IsNeighbouring(), FromXY(), GetHashCode(), GetNeighbours() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): Module.cs, GetPropertyModifier(), AcceptVisitor(), BuildModuleInfoPacket(), UpdateProperty(), Unequip(), ParentIsPlayer(), Perpetuum.Modules (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, CharacterExtensionCollection(), SelectById(), GetLevel(), GetAll(), GetEnumerator(), if() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Perpetuum.Services.Insurance, catch(), if(), InsurancePriceRefreshService, RefreshAsync(), Start() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToString(), ResetToDefaultValue(), ToDictionary(), NormalizeExtensionBonus(), AddToDictionary(), AppendToPacket(), Multiply() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): Egg.cs, AddSummoner(), Update(), WaitForSummonersState(), Summoner(), OnSummonSuccess(), if(), Enter() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), Perpetuum.Units, if(), Get(), GetEnumerator() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, Perpetuum.AdminTool.Economy, while(), LoadRawmatLast30Async(), LoadInsuranceCoverageAsync(), if(), EconomySinkRepository() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, foreach(), CalculateHashCode(), while(), ToDictionary(), if(), Perpetuum.Data (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, CleanUpHangarAccess(), ClearRole(), CleanUpCharacterPBSRoles(), Perpetuum.Groups.Corporations, HasAllRoles(), IsAnyRole(), HasRole() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, if(), Perpetuum.Zones.Teleporting, OnEnterZone(), TeleportColumn(), OnRemovedFromZone(), GetSourceList() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, foreach(), ArgumentOutOfRangeException(), DrawWorstSpotsMap(), DrawEllipseOnPoint(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, Perpetuum.ServerService2, catch(), if(), ExecuteAsync(), while(), ServerStart() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, converter(), ConvertEnumerableStringObject(), switch(), foreach(), ConvertLong(), ConvertIntArray(), ConvertInt() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), UpdateLeader(), Delete(), Perpetuum.Groups.Gangs, GetAll(), Get(), Insert() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, foreach(), ComputeChanges(), BuildStatChanges(), ComputeDeleteChanges() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, CreateSocketsAndAddGateways(), catch(), PmpSearcher(), PmpNatDevice(), IsSearchAddress(), Open.Nat.Pmp (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, DoSiegeCorporationSharePayOut(), AddOwnerIncome(), catch(), using(), GetMySitesLog(), IntrusionHelper (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ListEnvironmentDescriptions(), CollectBlockingHeight(), FromDictionary(), CollectEnvironmentData(), SampleEnvironment(), ToPosition(), ToDictionary() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, foreach(), OnTargetScanned(), ContainerScannerModule, if(), Visit() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, AddComponent(), UpdateCategory(), Perpetuum.AdminTool.NewItem, HasDuplicateIngredients(), if(), LoadFromClone() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, if(), GetDockingBase(), GetPricePerSecond(), GetStorage(), foreach(), CheckFacilitySlots(), return() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, SetupEffect(), OnError(), NoxModule(), AcceptVisitor(), AddProperty() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetAll(), AccountRepository, Delete(), GetAccessLevel(), PerpetuumException(), Update(), return() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), ThreatManager, GetOrAddHostile(), if(), Remove(), foreach() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, InsertStandingLog(), IStandingRepository, Perpetuum.Services.Standing, GetStandingForCharacter(), InsertOrUpdate(), GetAll() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, if(), AttachToUnit(), HandleMissionEvent(), foreach(), DropLootFromSecondaryDefinitionToZone(), ToDictionary(), ToString() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Perpetuum.Threading.Process, RemoveProcess(), RemoveFirstProcess(), IProcessManager, foreach() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, foreach(), AddProcess(), CompositeProcess(), AnonymousProcess(), Stop(), _updater() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, GetHashCode(), Equals(), CompareTo(), ToDictionary(), Perpetuum.EntityFramework, return() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnTestClick(), OnSaveClick(), OnCancelClick(), catch() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), LogEventBase(), CharacterTechTreeLogger(), GetLogEventRecords(), CorporationTechTreeLogger() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, Perpetuum.Services.Standing, GetReputationFor(), IStandingHandler, GetStandingsList(), GetStandingLogs(), ReloadStandingForCharacter() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnDiscardClick(), FindParentEntitiesVm(), OnDeleteEntityClick(), OnAddStatClick(), InitializeComponent(), OnSaveClick(), while() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemScoreSum(), CreateFromDictionary(), BuildComponents(), Perpetuum.Items.Templates, ModulesFromDictionary(), ItemsFromDictionary(), OnValidate() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), ReadXmlResponse(), IsValidClient(), Open.Nat.Upnp, IsValidControllerService(), lock(), CreateUdpClients() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, if(), CombatLogger(), Factory(), Expired(), catch(), Perpetuum.Zones.CombatLogs (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildInsertPackageWithItems(), BuildDeletePackageItem(), BuildInsertPackageItem(), BuildInsertPackage(), BuildDeletePackage(), foreach() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetMax(), CreateRelicZoneConfigFromRecord(), RelicZoneConfigRepository(), GetZoneRelicConfiguration(), RelicZoneConfigReader(), RelicZoneConfig() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, if(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, GatheringIndustrialDroneAI(), ReturnToHomePosition(), Update(), UpdateIndustrialTarget() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CanPayOut(), CancelAllCorporationOrders(), AddMember(), CanTransfer(), PrivateCorporation(), GetMemberRole(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): Presence.cs, AddFlock(), CreateAndAddFlock(), Presence(), OnFlockRemoved(), Log(), if(), OnFlockAdded() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, FromRecord(), ContainerLocator, DeleteFromDb(), ToDictionary(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, switch() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, Perpetuum.Zones.RemoteControl, RemoteChannelDeactivated(), SetBandwidthUsage(), Scoop(), RemoveFromZone(), OnUpdate(), OnBeforeRemovedFromZone() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): SAP.cs, SendSAPPlayerInfoPacketToPlayer(), SAPPlayerInfo(), OnRemove(), ExtendTimerOnce(), foreach(), if(), BroadcastSAPInfoPacket() (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Factory(), return(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PerpetuumException(), PlantHarvester(), if() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, PerpetuumException(), return(), while(), using(), GetTargetPlantType(), Deploy(), CountNonDiagonalPlants() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, return(), ToDictionary(), ToString(), Perpetuum, GetHashCode(), Equals() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Update(), while(), RemoveEffects(), OnEffectChanged(), EffectHandler(), foreach(), if() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), FindNextRoamingPosition(), while(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, TryGetMinSlope(), TryGetMaxHomeRange() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Insert(), Update(), Perpetuum.Services.Channels, IsMember(), GetAllByCharacter(), Get() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), Perpetuum.Services.Looting, SplittableLootGenerator(), LootGenerator(), Generate(), for() (+3 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), SetItemName, using(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendByte(), if(), AppendLong(), AppendInt(), AppendGuid(), for(), BinaryStream() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ObjectiveFilterOption(), OnPropertyChanged(), ScoringModeOption(), IsCategoryMatch(), foreach(), catch(), ActivityTypeOption() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4(), Encrypt(), for(), Decrypt(), Perpetuum, lock() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, CharacterWalletHelper(), AddToWallet(), Perpetuum.Accounting.Characters, TransferCredit(), SubtractFromWallet(), if() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, while(), Update(), Start(), AttachListener(), OnMessageReceived(), foreach(), Perpetuum.Services.EventServices (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnNewEntityClick(), EntitiesView(), OnApplyCategoryClick(), InitializeComponent(), OnCategoryTreeSelectedItemChanged(), while(), Perpetuum.AdminTool.Views (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, GetSpreadingBasedWinnerPlantType(), foreach(), for(), GetPlantRule(), GetPlantInfoForClient() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, CreateTeleportDescriptionFromRecord(), if(), GetAll(), TeleportDescriptionRepository(), Perpetuum.Zones.Teleporting, Insert() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Create(), Stop(), IsUpdateValid(), ProcessQueue(), Start(), foreach() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ZoneConfigurationReader(), ToDictionary(), IZoneConfigurationReader, foreach(), GetAll(), Perpetuum.Zones (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), GetExpiredVolunteers(), AddVolunteer(), IVolunteerCEOService, TakeOverCeoRole(), SendVolunteerStatusToMembers() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Perpetuum.RequestHandlers.FittingPreset, Sender(), if(), SendAllPresetsToCharacter(), GetFittingPresetRepository(), CharacterFittingPresetRepository() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, ZoneTicket(), if(), Perpetuum.Zones, TryDecrypt(), GetCharacterFromEncryptedTicket(), using() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnLogoutClick(), InitializeComponent(), Close(), MainWindow(), catch(), OnCommitClick() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, GetRandomModifier(), if(), Visit(), Perpetuum.Zones.Scanning.Scanners, foreach(), BuildIntrusionPacket() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, if(), for(), CheckNonConcreteAndThrow(), PutPlantOrThrow(), IsWallConditionsMatch(), IsPositionValidForPlantingOrThrow(), PlantSeedDeployer() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), PickClosestTerminalForProduction(), MissionTargetSuccessInfoGenerator(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoForFetch(), foreach() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetProductionPriceModifier(), GetResultingDefinitionFromCalibrationDefinition(), GetOriginalDefinitionFromPrototype(), IsItemResearchable(), GetProductionDuration(), GetPrototypePair(), Perpetuum.Services.ProductionEngine (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, CalculateDecalibrationPenalty(), SetRounds(), if(), return(), ProductionLine(), IsActive(), LoadByProductionId() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Insert(), Update(), Perpetuum.Services.Sparks.Teleports, GetCommon(), GetAllByCharacter(), Delete(), GetAll() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Perpetuum.Data, using(), SetParameters(), Timeout(), return(), ExecuteNonQuery(), DbConnectionFactory() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetToDeconstruct(), if(), SendAttackAlert(), OnOrphanedStateChanged(), OnOnlineStatusChanged(), OnConstructionLevelChanged(), SendNodeUpdate() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), GetFinishedAndLastMissions(), AddToFinishedMissions(), GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer(), GetSuccessfullyFinishedMissions() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Perpetuum.Zones.Beams, BeamBuilder(), NewBuilder(), Dispose(), if(), BeamExpiredCallback() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), DbQueryFactory(), CreateTransactionAsync(), CreateTransaction(), action(), using() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), if(), CanApplyEffect(), RemoteSensorBoosterModule(), Perpetuum.Modules.EffectModules (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ToString(), RemoveFlock(), OnFlockAdded(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnSpawned(), OnUpdate(), OnFlockAllMembersDead() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), if(), InitializeComponent(), OnAddThresholdClick(), OnFirstLoaded(), OnAddMemberClick() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): Item.cs, foreach(), AddPropertiesToDictionary(), CheckOwnerOnlyCharacterAndThrowIfFailed(), CanStackTo(), StackTo(), if(), UpdateAllProperties() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), Delete(), Insert(), foreach(), if() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, LoadFromClone(), foreach(), AddConfigRow(), if(), HasDuplicateConfigColumns(), Initialize() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, while(), if(), foreach(), SendAffectedPositions(), TerraformHandler(), ProcessAffectedPositions(), AffectedTile() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, Perpetuum.Accounting, if(), AccountWallet(), OnCommited(), OnBalanceUpdating(), GetBalance() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), PaybackCollateral(), GetLocalPublicContainer(), PaybackReward(), PaybackHalfCollateral(), if(), WriteLog() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetTimeExtensionBonus(), GetSlotExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), InsuranceQuery(), GetFeeExtensionBonus(), GetFacilityInfo() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), Log(), if(), OnAllMembersDead(), OnNpcCreated(), LootGenerator(), CreateMemberInZone() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), EnergyStateFactory(), IsHostile(), Enter(), if(), ActiveCoreState(), WarmUpCoreState() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, SetPrimaryUpdateDelay(), BuildPath(), if(), SetLockForHostile(), ProcessHostiles(), CombatAI(), UpdatePrimaryTarget() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckReinforcements(), FindSpawnPosition(), ExpireWave(), CheckState(), GetActiveReinforcments(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Kill(), IsDeconstructAllowed(), JoinChannel(), foreach(), AuthorizedCorpOfficers(), Perpetuum.Zones.PBS.DockingBases, OnUpdate() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Perpetuum.Services.TechTree, CreateFromDataRecord(), GetHashCode(), Extension(), GetEnablerExtension(), Traverse(), while() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, Perpetuum.Modules, UnitVisibility(), OnAction(), AddProperty(), ModifyValueByReactorRadiation(), GetDamageBuilder(), foreach() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, using(), SetTurretType(), Perpetuum.Zones.RemoteControl, foreach(), OnBeforeRemovedFromZone(), catch(), OnUpdate() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), DeleteByID(), Insert(), Get(), Perpetuum.Items.Templates (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, GetPropertyModifier(), CheckPowerGridForModule(), InitProperties(), UpdateRelatedProperties(), Perpetuum.Robots, BuildPropertiesDictionary(), CheckCpuForModule() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, SetGang(), GetUnit(), Perpetuum.Zones, RemoveUnit(), AddUnit() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Load(), InvalidOperationException(), Save(), while(), TryAddLanguage(), UnusedLanguages(), TryAddKey() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfoBuilder(), RelayInfo, ToDictionary(), if(), ConfigOnlyAllowAdmins(), Build() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), RemoveModPropertyRow(), Perpetuum.AdminTool.NewItem, RemoveAggModRow(), foreach(), AddModPropertyRow() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), PackItems, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), TcpConnection(), Receive(), OnReceived(), Disconnect(), OnHandleSocketException(), if() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, ApplySnapshot(), RefreshOriginalFromCurrent(), EntityDefaultSnapshot, OnIsQueuedChanged(), Perpetuum.AdminTool.Entities, EntityDefaultRow() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonPackageItem, SeasonObjective, Season, SeasonLeaderboardReward, SeasonCharacterPoints (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), CreateNew(), RefreshOriginalFromCurrent(), OnPropertyChanged(), Perpetuum.AdminTool.Templates, OnIsQueuedChanged() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), SetValue(), if(), Perpetuum.Zones.Terrains, GetValue(), fixed(), CopyFromStreamToArea() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, if(), foreach(), for(), GetNeighbours(), Position(), Vector2(), SqrDistance() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, if(), QuadTreeNode(), Remove(), GetNodes(), Perpetuum.Collections.Spatial, TryAdd() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, lock(), CheckTradersAndThrowIfFailed(), HandleRequest(), if(), catch(), using() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, while(), ToInt(), LoadAllAsync(), Perpetuum.AdminTool.Templates, if(), RobotTemplateEditorRepository() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnUpdateToDb(), ExtractWithinRange(), OnLoadFromDb(), OnInsertToDb(), GetDebugInfo(), Perpetuum.Zones.PBS.EnergyWell, SetOnlineStatus() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, LoadZoneTargets(), CreateFromRecord(), Init(), GetRunningMissionsSql(), CreateFromProgressUpdate(), foreach(), Perpetuum.Services.MissionEngine.Missions (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, if(), LoadRobot(), RobotHelper(), Perpetuum.Robots, IsSelected(), LoadRobotOrThrow() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactInfo(), GetArtifactLoots(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifactsByMissionGuid() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ActiveBonuses(), ToDictionary(), foreach(), MissionBonusCollector, RemoveBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), switch(), SocialConfirmPendingFriendRequest, Perpetuum.RequestHandlers.Socials, if(), HandleRequest() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Profiler, ExecutionTimeOf(), Perpetuum, if(), for(), CreateUpdateProfiler() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, BlockingInfo(), Perpetuum.Zones, DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit(), DrawBlockingByDefinition(), CleanEnvironmentByUnit(), DrawEnvironmentForDecor() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), Perpetuum.Modules, UnequipAmmoToContainer(), InitAmmo(), AddChild(), GetAmmo(), CheckLoadableAmmo() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, StrongholdPlayerStateManager(), Perpetuum.Bootstrapper.Modules, WeatherService(), Load(), WeatherEventListener() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Get(), Delete(), IReadOnlyRepository, Insert(), Perpetuum, IRepository (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Initialize(), ExtensionPickItem(), AddRow(), HasDuplicates(), foreach(), RemoveRow() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnCompletedTransaction(), Entity(), BaseInfoToDictionary(), if(), foreach(), OnSaveToDb(), OnRollbackTransaction() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, if(), BackgroundProcess(), catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, DoGetRelicListDictionary(), AddRelicToZone(), RefreshBeam(), while(), if(), SpawnRelic(), UpdateRelics() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), return(), Perpetuum, GetDefaultValue(), IsPublic(), GetFormula() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Flush(), Perpetuum.Log.Loggers, if(), while(), foreach(), catch() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSectorList(), ZoneSector, ToDictionary(), Perpetuum.RequestHandlers, foreach(), LoadAll() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Initialize(), AcceptVisitor(), foreach(), AreaBomb, if(), Perpetuum.Zones.Eggs (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, catch(), ToString(), GetExternalIPAsync(), GetSpecificMappingAsync(), Open.Nat.Pmp, RegisterMapping(), PmpNatDevice() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), if(), TimeoutException(), Write(), Perpetuum.Threading, ReadLock() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), HandleRequest(), Clear(), foreach() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, IsSet(), Set(), Describe(), Bit(), AttributeFlagsCatalog() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), SetupEffect(), switch(), ShieldGeneratorModule(), Perpetuum.Modules.EffectModules, if() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, CorporationEffect, SetupEffect(), OnRemoved(), if(), Perpetuum.Zones.Effects, OnTick() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, CleanUp(), catch(), if(), Perpetuum.Services.MarketEngine, Update(), using() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), SparkActivator(), if(), Activate(), Ice(), ExtensionPointActivator() (+2 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, ToString(), GetTargets(), OnTick(), OnRemoved() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, Perpetuum.AdminTool.ViewModels, SeasonsViewModel(), ShowSeasons(), OnShowPackagesChanged(), if(), foreach(), BackToList() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, ItemShopEntry(), foreach(), CreateItemShopEntryFromRecord(), EntriesToDictionary(), GetEntry(), IsInOperationRange(), Perpetuum.Services.ItemShop (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, ForceSpawnRelicAt(), GetRelicListDictionary(), IRelicManager, Perpetuum.Services.Relics, Stop(), Update() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Stop(), while(), Update(), Perpetuum.Threading.Process, if(), AsyncProcess() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, GenerateRareMaterials(), if(), RareMaterialInfo(), RareMaterialHandler(), Perpetuum.Zones.Terrains.Materials, CreateFromDbDataRecord() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), using() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), EffectiveAmount(), ProductionComponent(), Perpetuum.Services.ProductionEngine, IsSkipped(), ProductionLiveComponent (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), while(), PruneInactiveHostiles(), if(), WriteLog(), UpdateMovement(), BuildPath() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, Perpetuum.RequestHandlers.Markets, switch(), using(), if(), foreach(), HandleRequest() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, DeleteMember(), Perpetuum.Groups.Gangs, InsertMember(), UpdateMemberRole(), IGangRepository, UpdateLeader() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, SupportAI(), while(), UpdateMovement(), if(), RunSupportModules(), foreach(), EnsureLock() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, ApplySnapshot(), Perpetuum.AdminTool.Seasons, RefreshOriginalFromCurrent(), SeasonRow(), if(), SeasonSnapshot (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), Perpetuum.AdminTool.Editing, RawSqlChange(), ComputeBulkChanges(), BuildInsert(), BuildDelete() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, SetBalance(), GetBalance(), OnBalanceUpdating(), OnCommited(), Perpetuum.Accounting.Characters, CharacterWallet() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, if(), CreateInteractionBeam(), MissionStructure(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, ContainerMover, ContainerFinder(), if(), using(), Perpetuum.RequestHandlers, HandleRequest() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdatePlayerVisibility(), UpdateUnitVisibility(), switch(), OnUnitVisibilityUpdated(), SelectOptimalLockTargetFor(), OnUnitLockStateChanged(), OnUnitEffectChanged() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Update(), Perpetuum.Services.Relay, RefreshQueue(), Start(), Stop(), foreach(), catch() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRepairEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSReprocessEnablerNode, PBSResearchLabEnablerNode (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), Perpetuum.Modules, if(), OnRepair(), OnError(), OnAction() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, if(), Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), IdleAI() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), CategoryFlagsPickerWindow(), OnDoubleClick(), OnCancelClick(), InitializeComponent() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, RefreshAll(), Enter(), ActiveEnergyState(), if(), PBSHighwayNode(), foreach(), EnergyStateFactory() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), GetEffectiveRateLabel(), if(), OnActivityTypeChanged(), OnPropertyChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, if(), PBSActiveObjectAction(), PBSCoreTransmitter(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, GetDebugInfo() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), FittingPreset(), if(), Perpetuum.Robots.Fitting, CreateFrom(), ModuleInfo() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, CanUseAndCheckError(), SimpleSwitch, if() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), Perpetuum.AdminTool.Common, RefreshTemplatesAsync(), RefreshAllAsync(), while(), foreach() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Get(), foreach(), CreateRobotTemplateRelationFromRecord(), RobotTemplateRelations(), Init() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), GetTargetContainer(), Perpetuum.RequestHandlers, if(), HandleRequest(), CreateItemRequestHandler() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), BuildInsert(), foreach(), if(), Perpetuum.AdminTool.Editing, ComputeBulkChanges() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), if(), FormatConfigValue(), RawSqlChange(), foreach(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), Update(), SetValue(), OnAfterPropertyChanging(), CalculateValue(), NullProperty(), if() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, ClearAllConcrete(), Perpetuum.Zones.Terrains, return(), HasFlags(), SetFlags(), TerrainControlInfo (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, SetConcreteCircle(), CreateGarden(), action(), ClearConcreteCircle(), ClearPlantsCircle() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, if(), MineralScanResultItem(), Perpetuum.Zones.Scanning.Results, ToScanResult(), ToDictionary(), return() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, Perpetuum.AdminTool.Views, if(), OnReloadClick(), InitializeComponent(), OnLoaded(), SeasonsView() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetApplications(), ToDictionary(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplicationsByCharacter(), foreach() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneArmorMax(), Initialize(), AcceptVisitor(), ModifyDroneRemoteRepairAmount(), Perpetuum.Items.Ammos, ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, if(), Visit(), ItemEnablerExtensionChecker(), CheckExtensions(), Check() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, foreach(), GetNodesByArea(), GenerateNewNode(), if(), AddNode(), WriteLog(), TryGetNode() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Perpetuum.AdminTool.Data, if(), catch(), AuthOutcome, AuthenticateAsync(), Authenticator() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), GoodiePackHandler(), Redeem(), if(), for(), foreach(), CreateFromRecord() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, if(), GetResearchLevelByDefinition(), IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, ResearchKit(), GetCalibrationDefaults() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, ApplyEffect(), Perpetuum.Zones.FieldEffectGenerators, foreach(), CheckDeploymentAndThrow(), OnUpdate(), OnEnterZone(), GetTargetUnits() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), if(), RawSqlChange(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildInsert() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, Open.Nat.Utils, GatewayAddresses(), IPAddresses(), ipExtractor(), IPAddressesProvider, DnsAddresses() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, ProcessAreaHelper(), VisitTerraformingOperation(), return(), Prepare(), DoTerraform(), AcceptVisitor(), if() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.22
Nodes (9): Gate.cs, Gate(), for(), DeleteAndCleanUp(), if(), OpenOrClose(), UseGateWithCharacter(), using() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingsHolder(), StandingHandler(), SetStanding(), SendStandingDataChangedToHosts(), OnStandingUpdated(), foreach(), if() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SetActivePresence(), ToString(), SapAttackerPresence(), Perpetuum.Zones.NpcSystem.SapAttackers, DeactivatePresence(), IsActivePresence() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), foreach(), CreateLoots(), Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), if() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), SetData(), SetupMessageSender(), MessageBuilder(), SetCommand(), ToCharacters(), if() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DistanceFalloff(), DirectionToVector(), DirectionTo(), ReverseTensionedEaseInEaseOut(), TensionedEaseInEaseOut(), Vector2(), Perpetuum (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, if(), foreach(), BuildDelete(), BuildInsert() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, MappingException(), if(), CreatePortMapListen(), InternalCreatePortMapAsync(), CreatePortMapAsync(), DeletePortMapAsync(), while() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, LoadPlayerAndSendReply(), EnqueuePlayer(), GetQueueInfoDictionary(), IZoneEnterQueueService, RemovePlayer(), SendReplyCommand() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), RandomizeDirection(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, foreach(), BuildPacket() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), Update(), MarketAutoOrdersManager, RecalculatePricesAndRenewOrdersAsync(), Perpetuum.Services.MarketEngine, Stop(), Start() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), GetTeleport(), GetTeleportDescription(), Perpetuum.RequestHandlers.Zone, VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), using() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), DynamicArtifactInfo(), ArtifactInfo(), ToString(), NonPersistentArtifactInfo(), Perpetuum.Zones.Artifacts (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, PublicContainer, return(), if(), CreateWithRandomEID(), GetOrThrow(), AcceptVisitor() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Start(), GetBonus(), EndEvent(), SetEvent(), GetTimeRemained(), Perpetuum.Services.EventServices, Update() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Factory(), AddMember(), ReprocessSession(), GetQueryDictionary(), Perpetuum.Services.ProductionEngine, WriteSessionToSql() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, IsBanned(), GetBannedCharacters(), ChannelBanRepository, Ban(), UnBan(), UnBanAll() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, ToString(), ToDictionary(), Perpetuum.GenXY, FromDictionary(), FromObject(), GetHashCode(), IsEmpty() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, AdministerDelivery(), catch(), foreach(), SendCommandWithTransportAssignmentsAndContainer(), TransportAssignment(), PrepareDeliverOneAssignment(), using() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), SetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, DeactivatePresence(), IsActivePresence(), NpcReinforcementWave() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), OnError(), OnNext(), IEventProcessor (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, TransactionLogEventBuilder, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Common.Loggers.Transaction, SetCreditChange(), Build(), SetCreditBalance() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsConfigMissionAvailable(), IsCollectorAvailable(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine, IsMissionRunningWithThisCategoryAndLevel() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, catch(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned, using() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSMakeConnection, if(), foreach(), HandleRequest() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, BuildScanOneTileResultPacket(), foreach(), if(), using() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), GetIndustrialCorpByAlliance(), if(), IsCorporationDefault(), LoadAllianceInfo(), GetAllianceEidByRace(), GetAllianceEidByPostFix() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), Perpetuum.Zones.CombatLogs, if(), switch(), Factory(), CombatSummary() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Channel(), Delete(), Insert(), GetAll(), ChannelRepository(), Perpetuum.Services.Channels (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, GetTrade(), if(), lock(), AddTrade(), ClearTrade() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, ZoneSmooth, return(), Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), CalculateBufferOffset() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, DecayChanceProperty(), AddProperty(), CalculateValue(), CpuProperty(), PowerGridProperty(), SimulateFitting(), if() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), IsBanned(), GetBannedCharacters(), IChannelBanRepository, Ban(), UnBan() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetMembers(), GetFlockOrThrow(), MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), foreach() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, IRelicLoot, Perpetuum.Services.Relics, GetRelicLoots(), CreateRelicLootFromRecord(), GenerateLoot(), foreach() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, Start(), Update(), switch(), Lock(), Cancel(), AcceptVisitor() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), EntityDynamicProperties, Set(), Perpetuum.EntityFramework, Remove(), return(), Clear() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): Mission.cs, LoadIssuer(), Mission(), switch(), if(), InitIssuer(), GenerateMissionFromRecord(), ArgumentOutOfRangeException() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), Perpetuum.AdminTool.ViewModels, LoadAsync(), if(), catch(), foreach() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, CanRefresh(), foreach(), EconomySinkEffectivenessViewModel(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, RefreshAsync() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), GetAll(), CreateLogEventFromRecord(), GetLogEventRecords(), if(), Perpetuum.Services.TechTree (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), LoadIssuer(), Perpetuum.Services.MissionEngine.Missions, CoinQuantity(), CheckConsistency(), foreach(), AcceptVisitor() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, DirectMessenger(), ChatEcho(), Perpetuum.Services.EventServices, NpcChatEcho(), using(), HandleMessage() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), Perpetuum.Timers, Update(), IntervalTimer(), if(), action() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, OnRowChanged(), Discard(), RemoveSelectedStat(), EntityDetailViewModel(), EnqueueDelete() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), OnAction(), CreateEffect(), if(), GetProperties(), EccmModule() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), Perpetuum.Zones.PBS, PBSStandingController(), IHaveStandingLimit, if(), AddStandingInfoToDictonary() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, if(), CreatePassableBitmap(), CreateBitmap(), Bitmap(), SaveBitmap(), SaveBitmapHelper() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): LandMine.cs, UpdateUnitVisibility(), LandMine, Perpetuum.Zones.LandMines, OnUpdate(), IsInRangeOf3D(), OnUnitsFound(), AcceptVisitor() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, Perpetuum.Bootstrapper.Modules, if(), LoggersModule, LoggerCache(), ChannelLogger(), Load() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, switch(), ArgumentOutOfRangeException(), if(), Perpetuum.Bootstrapper.Modules, foreach(), Load() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), RefreshNow(), Perpetuum.AdminTool.ViewModels, LoadAsync(), CanRefreshNow(), AutoMarketViewModel() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, if(), GetHistory(), Perpetuum.Players, WriteLogEventToDb(), PlayerDeathLogger(), Write() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), ToDictionary(), ICharacterSocial, GetFriends(), GetFriendSocialState(), RemoveFriend() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, AcceptVisitor(), UpdateProperty(), CalculateValue(), switch(), GetDamageBuilder(), CheckAccuracy(), Perpetuum.Modules.Weapons (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, if(), foreach(), Create(), PerpetuumException(), ToString(), SetData() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, NotImplementedException(), GetAll(), GetAllByAccount(), Get(), CachedCharacterProfileRepository(), Perpetuum.Accounting.Characters (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), ApplyEffect(), CheckDeploymentAndThrow(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), OnEnterZone() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CombatLogSaver(), CreateReportData(), foreach(), SaveParticipantsToDb(), Save(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), SaveToDb(), Perpetuum.Zones.Intrusion, Get(), if(), IntrusionSiteInfo() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, NewToken(), Perpetuum.Zones.Effects, ToString(), if(), EffectToken(), GetHashCode() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), Initialize(), AddRow(), HasDuplicateFields(), foreach(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllSparkExtensions(), GetRobotComponentExtensionBonus(), GetExtensions(), Perpetuum.Services.ExtensionService, GetAllMajorExtensions(), foreach(), GetAllCorporationExtensions() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, EffectHelper(), foreach(), GetEffectDefaultModifiers(), GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectInfo() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), DeleteRegisteredMembers(), Perpetuum.Zones.ProximityProbes, foreach(), GetRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter() (+1 more)

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, public(), if(), Perpetuum.Services.EventServices, DiscordPinStateRepository, return(), Upsert()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), RedeemableItemRedeem(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), LogMessage(), Format(), Perpetuum.Common.Loggers, ChatLogEvent(), ChatLogFormatter

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Insert(), Get(), foreach(), Perpetuum.Zones.NpcSystem.Flocks, PerpetuumException(), LoadAllConfig(), Update()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, GetHistory(), Format(), Perpetuum.Services.MarketEngine, LogEventFormatter(), MarketTaxChangeLogger(), Log()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, MappingException(), GetXmlDocument(), foreach(), BuildMessageBody(), BuildHttpWebRequest(), catch()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, InitializeComponent(), if(), AddSetThresholdWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddPresenceRowWindow(), foreach(), OnAddClick()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, OnAction(), RemoteControlledDrillerModule(), Perpetuum.Modules, if(), DoExtractMinerals(), AcceptVisitor()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AcceptVisitor(), SetupEffect(), TargetPainterModule(), AddProperty(), if(), Perpetuum.Modules.EffectModules

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, PerpetuumException(), using(), SparkTeleportSet(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, MissionTargetRewardCalculator(), if(), Log(), PayReward(), PayQuantityAndReward(), PayAsArtifact(), PayAsMineral()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), switch(), if(), VisitTeleport(), VisitMobileTeleport(), TeleportUse(), ValidatePlayer()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), using(), foreach(), catch(), Perpetuum.Accounting, Start(), Stop()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetArea(), GetValue(), SetValue(), SetArea(), Perpetuum.Zones.Terrains, ILayer

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, OnFinishOrNextClick(), Perpetuum.AdminTool.Views, SeasonWizardWindow(), if(), Close(), InitializeComponent()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, foreach(), DockAll(), catch(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, using(), PerpetuumException(), if(), HandleRequest(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, HandleRequest(), foreach(), using(), TechTreeDonate(), if(), Perpetuum.RequestHandlers.TechTree

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, if(), HandleRequest(), ZoneDecorDelete, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), Perpetuum.Zones.Intrusion, AppendTopScoresToPacket(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest(), while(), StartMission(), using(), StartAsync()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, OptimalRangeProperty(), if(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), AddEffectModifier(), CalculateValue()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Templates

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), NpcLootSnapshot, Perpetuum.AdminTool.Loot

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), Remove(), catch(), AutoMarketTradeListViewModel(), LoadAsync(), AddItem(), Perpetuum.AdminTool.ViewModels

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyNicFlowViewModel(), catch(), var(), TotalIn(), RefreshAsync()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), AddAutoMarketItemWindow(), OnAddClick()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockSnapshot, FlockRow()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), if(), Perpetuum.Zones.Teleporting.Strategies, DoTeleportAsync(), catch(), Factory()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, LoginViewModel(), LoginAsync(), Cancel(), switch(), Perpetuum.AdminTool.ViewModels, OpenSettings()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), CreateFromRecord(), NpcReinforcements(), CreateOreNPCSpawn()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), PickRandomItem(), if(), AcceptVisitor(), Perpetuum.Items, LotteryItem()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), CommandsModule, GetCommands(), foreach(), Perpetuum.Bootstrapper.Modules, typeof()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, AddInfoToDictionary(), CreateTMCoin(), CreateASICoin(), if(), PerpetuumException(), RemoveFromContainer()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, GetInfos(), GetGenerators(), Generate(), ILootGenerator

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, return(), Perpetuum.Containers.SystemContainers, SystemContainer(), GetByName(), AcceptVisitor(), if()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, AddInfoToDictionary(), GetInfo(), Perpetuum.Services.TechTree, TechTreeService(), GetUnlockedNodes(), NodeUnlocked()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), catch(), CanRefresh(), AutoMarketRawMaterialsViewModel(), RefreshAsync(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Start(), Update(), TimeKeeper(), SetStart(), Perpetuum.Timers, Reset()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), CheckTargetConsistency(), if(), ResetMyDictionary(), SetTargetPosition_ConfigTarget(), switch(), PerpetuumException()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, MineralScanResultDelete, using(), HandleRequest(), foreach(), if()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Extend(), Update(), ToString(), Reset(), TimeTracker()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), return(), Perpetuum.Zones.Training, if(), GetTrainingCorporation(), AcceptVisitor()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, DeletePortMapAsync(), CreatePortMapAsync(), catch(), RenewMapping(), RenewMappings(), ReleaseMapping(), foreach()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), return(), Perpetuum.Bootstrapper.Modules, NpcsModule, if(), Load()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, CalculateSlope(), OnAltitudeUpdated(), if(), OnAltitudeAreaUpdated(), return(), SetValue(), Perpetuum.Zones.Terrains

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), OnOkClick()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), CollectComponentsFromIndustrialMissions(), ToDictionary(), ToString(), SetComponentsFromRunningTargets(), SetTargetDefinition()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), GetCurrentWeather(), IWeatherService, Perpetuum.Services.Weather, Perpetuum.Zones

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, ToDictionary(), PlantPhase, while(), Perpetuum.Zones.Terrains.Materials.Plants, IsBlocking(), GetNextState(), if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, InitializeComponent(), OnAddClick(), OnReloadClick(), RobotTemplateRelationsView(), while(), OnSaveClick(), Perpetuum.AdminTool.Views

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Stop(), Update(), Start()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), AppendToPacket(), LootItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Equals(), AcceptVisitor(), ToString(), UnitLock(), if(), Perpetuum.Zones.Locking.Locks

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, if(), ActivityEvent(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketBuyItem()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, foreach(), DeleteRelatedExtensions(), SetRelatedExtensions(), Perpetuum.Services.Sparks

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, CreateUnit(), catch(), if(), GetAll()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, UpdateLoop(), while(), Stop(), Perpetuum.Threading.Process, RemoveProcess(), AddProcess(), Start()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, if(), BuildAndAddToZone(), SetOutpost(), PopRelic(), SAPRelic, Perpetuum.Services.Relics

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, MissionHandler(), if(), SignalParticipationAsync(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), foreach()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), Perpetuum.Containers, InfiniteBoxContainer, Create(), AcceptVisitor(), if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), Perpetuum.Containers, LimitedCapacityContainer, PerpetuumException(), GetMaximalQuantity()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, GetVolunteer(), catch(), AddVolunteer(), ClearVolunteer(), using(), Perpetuum.Groups.Corporations, TakeOverCeoRole()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, SaveToDb(), Perpetuum.Containers, and(), ClearLog(), in(), ContainerLogEntry, LogsToDictionary()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), DequeueAccountInfo(), lock(), if(), while(), SignInInfo(), SendQueueInfoToWaitingClients()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd(), using(), Perpetuum.RequestHandlers.RobotTemplates

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), Update(), Start(), Perpetuum.Threading.Process, Create(), AnonymousProcess()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetupEffect(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), SetRenewRequired(), Unequip(), while(), switch()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, ToString(), if(), foreach(), CheckArguments(), Command()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), ProcessEnquedAreas(), Init(), ProcessStuff(), for(), foreach(), if()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, ICentralBank, SubAmount(), Update(), Perpetuum.Common, CentralBank, AddAmount()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, SetBonusEffectApplicator, Update(), Perpetuum.Robots.EquipmentSets, foreach(), ApplySetEffect(), if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), Perpetuum.Modules, OnAction(), if(), DoHarvesting(), AcceptVisitor()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, ZonePlaceWall, using(), HandleRequest(), for(), Perpetuum.RequestHandlers.Zone, if()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), using(), if(), CorporationVolunteerForCeo(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), if(), MatchesFilter(), AddSetThresholdViewModel(), OnFilterTextChanged()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), MatchesFilter(), OnFilterTextChanged(), AddAutoMarketItemViewModel(), foreach()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitEffectChanged(), AcceptVisitor(), AddLock(), OnEnterZone(), OnUpdate(), OnUnitTileChanged(), Perpetuum.Zones.NpcSystem

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, foreach(), EquipmentSetBonusCalculator(), Compute(), EquipmentSetBonusResult(), if(), Perpetuum.Robots.EquipmentSets

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), if(), CharacterCleaner(), CleanUp(), Perpetuum.Accounting.Characters, MissionForceAbort()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, if(), AddProperty(), CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect(), IndustrialRemoteControllerModule()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnBalanceUpdating(), CorporationWallet(), GetBalance(), Perpetuum.Groups.Corporations, SetBalance(), OnCommited()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, if(), AcceptVisitor(), foreach(), BlurTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), ResetLineOfSight(), GetLineOfSight(), ExpiringLosHolder(), Perpetuum.Units, if()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRentHangar(), if(), PerpetuumException(), using()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithOwner(), WithPropertyModifier(), WithDuration(), foreach(), Build(), EffectBuilder(), if()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), TeleportToAnotherZone(), if(), Perpetuum.Zones.Teleporting.Strategies, Factory()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, MatchesAnyRoot(), CategoryFlagsMask(), BuildFilteredList(), GetTierLabel(), return(), Perpetuum.AdminTool.Packages, while()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), Perpetuum.AdminTool.Common, CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, ConvertBack(), Convert()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Delete(), CreateVolunteerCEOFromRecord(), Get(), Insert(), Update(), NotImplementedException(), Perpetuum.Groups.Corporations

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Update(), Remove(), IPseudoThreatManager, AddOrRefreshExisting(), AwardPseudoThreats(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), SparkSetDefault(), using(), if(), Perpetuum.RequestHandlers.Sparks

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, ProductionCostReader(), ProductionCost, IProductionCostReader, GetProductionCostModByED(), GetProductionCostByED()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CanUseAndCheckError(), CreateInteractionBeam(), CheckErrorAndOmitSwitchActive(), Use(), MissionSwitch(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions, GetMissionLog(), HandleRequest(), if()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, if(), MtProductRepository, Perpetuum.Accounting, GetAll(), Get(), CreateMtProductFromRecord()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetRichestTile(), TargetRandomTile(), TryInvokeStrategy(), TargetPoorestTile()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToItem(), ToPacket(), ToString(), ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddEnablerExtension(), AddResearchCost(), AddTechTreeRow(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), Initialize()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetPrimaryUpdateDelay(), UpdatePrimaryTarget(), while(), BuildPath(), if(), CombatDroneAI(), SetLock()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadAllAsync(), PresenceRepository(), while(), PresenceLoad, LoadZoneSpawnPicksAsync(), Perpetuum.AdminTool.Npc

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, return(), IsInsured(), if(), DeleteAndInform(), DeleteInsurance(), SendInsuranceListToCharacter(), InsuranceHelper()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), RelocateItem(), Perpetuum.Robots, AcceptVisitor(), AddItem(), ReloadItems()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, LoadFromClone(), BasicPanelViewModel(), OnCategoryFlagsChanged(), OnDefinitionNameChanged(), SuggestName(), SuggestDescriptionToken(), Perpetuum.AdminTool.NewItem

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), GetAll(), CachedReadOnlyRepository(), Get(), Perpetuum, NotImplementedException()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, if(), HandleRequest(), AddSafeSpawnPoint(), Sender(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest(), GangKick(), if()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Perpetuum.AdminTool.ViewModels, RemoveSelected(), Load(), TranslationsViewModel(), TryAddLanguage(), TryAddKey(), Save()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, MineDetectorModule(), AddProperty(), AcceptVisitor(), if()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), InterzonePresenceConfigReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), foreach()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), Perpetuum.Services.ExtensionService, GetHashCode(), Equals(), ExtensionBonus(), if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, foreach(), ComposeValue(), AttributeFlagsPickerViewModel(), BitItem(), if(), Perpetuum.AdminTool.ViewModels

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, if(), Entry(), Describe(), CategoryFlagsCatalog(), foreach()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, if(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadRuleByName(), LoadPlantRulesWithOverrides()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, TargetBlinderModule(), if(), AcceptVisitor(), AddProperty()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ChannelMember(), Perpetuum.Services.Channels, HasRole(), WithRole(), ToString()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), OnIsLoadingChanged(), AutoMarketOrdersViewModel(), OnCategoryFilterChanged(), catch(), Perpetuum.AdminTool.ViewModels

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, using(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, IRoamingPresence, Log(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, RoamingPresence(), OnSpawned()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), if(), HandleRequest(), GangSetLeader()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, GenerateNoise(), foreach(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, while(), if()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), GetAll(), Delete(), IMineralNodeRepository

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), if(), Update(), Visit(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), while(), OnAddClick(), NpcLootView(), InitializeComponent(), OnReloadClick()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, if(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), Visit(), MissionLocation(), PerpetuumException()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), CreateSuccessBeam(), CreateInteractionBeam(), catch(), AcceptVisitor()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Perpetuum.Network, ITcpConnection, Disconnect(), TcpConnectionEventHandler(), Send(), Receive()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, GrowthState(), GrowSpawnState(), for(), OnSpawned(), NPCBaseSpawnState(), if(), NPCBaseGrowthState()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule, foreach(), if(), BuildScanResultPacket(), OnTargetScanned()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), GetTerminalPositionsFromZone(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), foreach(), if()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, InitializeComponent(), AddLanguageWindow(), if(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers, using(), HandleRequest(), foreach(), if()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), using(), ItemShopBuy

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Perpetuum.Data, Commit(), GetValue(), Transactional, SetValue(), Rollback(), Prepare()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, using(), ZoneDrawRamp, RampSample, Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues(), PerpetuumException()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, if(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, Perpetuum.Units, UnitProperty(), IsRelated(), if(), CalculateValue(), foreach()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), if(), AddSetMemberWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AddFlockRowWindow(), foreach(), OnCancelClick(), OnAddClick()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), Perpetuum.RequestHandlers.FittingPreset, if(), foreach(), FittingPresetApply(), HandleRequest()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), AddProperty(), EnergyDispersionEventArgs(), ModifyValueByReactorRadiation(), Perpetuum.Modules, if()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, OnMemberDead(), GetRespawnTime(), GetNextSpawnTime(), ToString(), ToDictionary(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), while(), Perpetuum.Zones.Finders.PositionFinders, FindPositionWithinIsland(), Find(), if()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, CollectCoreConsumption(), foreach(), GetTargetUnits(), OnPropertyChanged(), PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, TryDequeue(), while(), PriorityQueue(), Enqueue(), Perpetuum.Collections, if()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, if(), HandleRequest(), GangLeave(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, HandleRequest(), GangDelete(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), if()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, if(), _action(), CreateWithRandom(), Update(), TimerAction(), Perpetuum.Timers

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, Get(), CharacterExtensions(), Clear(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, Perpetuum.Accounting.Characters, GetAllByAccount(), GetAll()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), RefreshOriginalFromCurrent(), PresenceSnapshot, ApplySnapshot(), CreateNew(), Perpetuum.AdminTool.Npc

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), SelectPrimaryTarget(), Exit(), Enter(), Update()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, CreateAndConfigureRcu(), AddProperty(), SetupEffect(), SupportRemoteControllerModule(), if(), Perpetuum.Modules

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot(), Perpetuum.EntityFramework, foreach(), LoadOrThrow()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, Perpetuum.Players.ExtensionMethods, foreach(), SendStartProgressBar(), ToCharacters(), SendPacket(), SendEndProgressBar()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), ToString(), PayOut(), Perpetuum.Services.Insurance, InsurancePayOut()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, PerpetuumException(), LoadItemAndResearchKit(), return(), EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), if()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), Update(), Insert(), Perpetuum.Services.Channels, IChannelRepository

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithFalloff(), WithExplosionRadius(), WithDamage(), WithAttacker(), if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, if(), HandleRequest(), foreach(), ExtensionRevert, Perpetuum.RequestHandlers.Extensions, using()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, if(), CalculateValue(), switch(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), IsRelated()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), switch(), IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), Perpetuum

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), Perpetuum, IsInRange(), if(), for(), GetAngle()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, if(), CorporationVoteCast, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), Perpetuum.Network, ListenerHelper(), catch(), AcceptSocketCallback(), if()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), FindArtifactPosition(), while(), HasArtifacts(), Perpetuum.Zones.Artifacts.Generators, GetNextArtifactType()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Perpetuum.Services.Sessions, SessionCountWriter(), Update(), WriteSessionCountToDb(), Stop(), Start()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner(), using(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, Perpetuum.Items.Templates, if(), GetAll(), Get(), CreateRobotTemplateFromRecord()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), CreateArtifactFromRecord(), GetArtifactInfo(), GetArtifactLoots()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), HandleRequest(), GangSetRole(), Perpetuum.RequestHandlers.Gangs, if()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, using(), PerpetuumException(), HandleRequest(), GateSetName, if()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), Equals(), BlockingInfo(), return(), SetFlags(), Perpetuum.Zones.Terrains

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, ToDictionary(), GetServerPosition(), GetHomogeneousPosition(), DecorDescription, FindQuaternionRotationAndMirror(), FindQuaternionRotation()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Undock, Perpetuum.RequestHandlers

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, using(), foreach(), HandleRequest(), if(), MineralScanResultMove

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, Perpetuum.RequestHandlers.Markets, using(), if(), HandleRequest(), foreach(), MarketInsertAverageForCF()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), DisplayException(), catch(), Perpetuum.Server, if(), foreach()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, LoadAll(), Factory(), GetPresences(), _presenceFactory(), Update(), Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, Factory(), DeliveryHelper(), EnqueueProgressInfo(), AddKeys(), if()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, IsNullOrEmpty(), action(), for(), default(), while(), return(), Perpetuum

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), Start(), Update(), SelectRandomDirection(), RandomMovement()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetFacilityInfo(), foreach(), GetAdditiveComponent(), return(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), SetFriendSocialState(), GetFriends(), foreach(), GetFriendSocialState(), Perpetuum.Services.Social, RemoveFriend()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), catch(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades, lock()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, TradeBegin(), CheckTradersAndThrowIfFailed(), catch(), if(), HandleRequest()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): Effect.cs, AppendToStream(), EffectFactory(), ApplyTo(), EffectEventHandler(), OnTick(), Update(), Perpetuum.Zones.Effects

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), SearchForMissionOwnerAndSubmitKill(), IsHostile(), if(), EnqueueKill(), Npc(), IsWalkable()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), Perpetuum.Zones.Intrusion, RemovePlayerInfo(), OnUpdate()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, Perpetuum.Zones.Locking, LockVisitor, ILockVisitor, VisitLock(), VisitTerrainLock(), VisitUnitLock()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), Stop(), if(), GetByCharacter(), Add(), GetByAccount(), OnSessionAdded()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, ChangeModule(), foreach(), EquipModule(), IsRobotAllowed(), return(), InitModules(), if()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, InitItems(), foreach(), EntitiesModule, Perpetuum.Bootstrapper.Modules, Load(), NamedParameter()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, GetDestinationZones(), GetAll(), foreach()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Perpetuum.AdminTool.ViewModels, BuildSnapshot(), ConnectionSettingsViewModel(), var(), Save(), TestAsync()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Update(), Perpetuum.Services.MarketEngine, WriteRobotPrices(), foreach(), if(), MarketRobotPriceWriter()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, StackItems, using()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsApproximatelyEqual(), Clamp(), if(), return(), IsZero(), Mix(), IsInRange()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), while(), LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), Perpetuum.AdminTool.Economy

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetEnablerExtensions(), GetCharacterDefaultExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), IExtensionReader, GetExtensions()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, Perpetuum.Services.Daytime, GetDayState(), if(), FromTime(), FromCurrentTime(), GameTimeInfo()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, GetHistory(), CorporationLogger(), Factory(), WriteLogEventToDb(), SetMemberRole(), Perpetuum.Groups.Corporations.Loggers

### Community 667 - "Entity (Community 667)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), ResetTimer(), GetRobotComponent(), foreach(), CheckEnergySystemAndThrowIfFailed(), if()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, LoadCorporateInfo(), Get(), FlushCache(), GetAnyInfoDictionary(), ToDictionary(), RemoveFromCache(), Perpetuum.Groups.Corporations

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), OnTick(), if(), GetTargets(), GangEffect

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, IsItemTrashed(), Get(), Trashcan, return(), MoveToTrash(), Perpetuum.Containers.SystemContainers

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, KillingBlowEventArgs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Add(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), NpcSafeSpawnPointsRepository()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete(), Add(), ISafeSpawnPointsRepository, GetAll()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, IsValid(), if(), GetRandomTargetPosition(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, Perpetuum.Zones.NpcSystem, GetActivePresence(), GetAllActivePresences(), GetNextPresence(), HasActivePresence()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, Perpetuum.Zones.Intrusion, ResetDecayTimer(), if(), DoDecay(), OutpostDecay(), OnUpdate()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), SimpleTileTerraformingOperation(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, VisitMineralLayer(), VisitGravelLayer(), GenerateMineralNode(), Execute(), if()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), foreach(), CalculateKersValue(), TakeDamage(), ProcessFirstDamage()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, while(), return(), var(), PartRef(), ParsePartIds(), ExportAsync(), Perpetuum.AdminTool.Export

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, if(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, Get(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, lock(), LoadPlayerAndSendReply(), if(), SendReplyCommand(), while(), ZoneEnterQueueService(), OnQueueChanged()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), ShoundRenew(), switch(), Open.Nat, Equals(), GetHashCode(), IsExpired()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, AddProperty(), StealthModule(), Perpetuum.Modules.EffectModules, SetupEffect(), CalculateCorePerTick()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), for(), while(), if(), foreach(), CreateTerrainDataFilename()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, FlockConfigurationRepository(), Delete(), cast(), if(), GetAllByPresence(), GetAll()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, HandleRequest(), if(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper(), if(), foreach(), GetWorldTargets()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), MarketFlush()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), if()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCancelClick(), OnCreateClick(), Perpetuum.AdminTool.Views, InitializeComponent(), NewEntityWindow()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), foreach(), ApplyRobotPropertyModifiers(), if(), OnUpdateProperty(), Module()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), using(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), DeleteArtifact(), InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, ZoneArtifactRepository()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), while(), PopulateModulePicks(), CategoryFlagsMask(), OnModuleDefinitionChanged(), Perpetuum.AdminTool.ViewModels

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, for(), Factory(), ToDictionary(), WriteToSql(), Perpetuum.Services.ProductionEngine, Init()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), RandomResearchKit()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, catch(), Perpetuum.Host, if(), OnStateChanged()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic(), ArenaRelic

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, Perpetuum.Services.MissionEngine.Missions, if(), FromRecord(), InsertToDb()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), return(), ExecuteTerraforming(), if(), CalculateBufferOffset(), DisplaySlopesFromBuffer()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel(), MatchesFilter(), OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), if(), RefreshFilter(), RebuildPickItems(), catch(), foreach()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), foreach(), SeasonStatisticsViewModel(), Refresh(), Perpetuum.AdminTool.ViewModels

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, HandleRequest(), foreach(), CorporationDocumentOpen, if(), Perpetuum.RequestHandlers.Corporations

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, AddTrade(), ClearTrade(), GetTrade(), Perpetuum.Services.Trading, ITradeService

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, if(), ProductionInProgressCorporation(), foreach()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, InsertToDb(), DeleteFromDb(), Perpetuum.Groups.Corporations.Applications, Converter, GetAllByCharacter(), Convert()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), Perpetuum.Items, if(), ItemPacker, Pack(), foreach()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo(), if(), Kiosk()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, AwardPseudoThreats(), if(), Update(), AddOrRefreshExisting()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, Perpetuum.Zones.PBS, GetMaxRegisteredCount(), GetRegisteredCharacters(), CharactersRegisterHelper(), ReloadRegistration()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), RemoveInvite(), Perpetuum.Groups.Gangs, OnGangDisbanded(), foreach(), GetInvites()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), OnFirst(), if(), SendMailStatusAsync(), BuildStatusMessage(), ExpiringPBSDockingBase()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), AcceptVisitor(), ModifyValueByReactorRadiation(), Perpetuum.Modules, OnAction(), OnError()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, OnAction(), if(), ConsumeAmmo(), CoreBoosterModule()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, HandleRequest(), foreach(), ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, if()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Socials, SocialDeleteFriend

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), foreach(), ForceFactionStandings()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), PresenceFlocksWindow()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, NewTemplateWindow(), InitializeComponent(), OnCreateClick(), OnCancelClick()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, RiftSpawnPositionFinder(), while(), Update(), Perpetuum.Services.RiftSystem, OnRiftRemovedFromZone(), if()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, catch(), LargeHarvesterModule(), if(), DoHarvesting(), Perpetuum.Modules, CreateBeam()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), HasFlag(), SetFlag(), EntityAttributeFlags(), Perpetuum.ExportedTypes

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), PlaceOneType(), SendDrawFunctionFinished(), foreach()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), if()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, GenerateArtifacts(), CompositeArtifactGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators, AddGenerator()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, using(), if()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository, Init()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, Calculate(), _calculator(), Heuristic(), HeuristicCalculator()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), UpdateAggro(), NpcReinforcementSpawner(), if(), CleanupAllAttackers(), foreach()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, if(), lock(), EventListenerService(), catch(), NotifyListeners(), PublishMessage()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcDeleteSafeSpawnPoint, SendSafeSpawnPoints(), using()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), NpcPlaceSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), AddSafeSpawnPoint()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach(), MarketGetInfo, catch()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), TerrainLock()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), PerpetuumException(), Perpetuum.Common.Loggers, Log(), BuildCommand()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, Parse(), ToBytes(), Message()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, PerpetuumException(), RespecToken, Perpetuum.Items, if(), Activate()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitLiquidLayer(), VisitGravelLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals, while(), VisitOreLayer()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, HighScoreService, UpdateHighScore(), Perpetuum.Services.HighScores, where(), GetHighScores(), GetCharacterHighScores()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, foreach(), OnTakeOver(), IncrementNpcScore(), OnDamageTaken(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion

### Community 912 - "Entity (Community 912)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), Perpetuum.Zones, HarvestLogEntry, EnqueueHarvestLog(), Factory(), Update()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), HandleRequest(), NpcAddSafeSpawnPoint, using()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Search(), Receive(), ISearcher, Open.Nat.Discovery, AnalyseReceivedResponse()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), HandleRequest(), MissionFlush(), Perpetuum.RequestHandlers.Missions, foreach()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, KioskInfo

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), foreach(), if(), Perpetuum.Zones.Teleporting, ToDictionary()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), Perpetuum.Modules.Weapons, FirearmWeaponModule(), AddProperty(), CheckAccuracy()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionRemoveFacility()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDock, ForceDockAdmin(), HandleRequest(), using()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), ZoneSetRuntimeZoneEntityName, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), GetFinishedAndLastMissions(), if(), SelectAndStartConfigMission(), SelectAndStartRandomMission(), PerpetuumException()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, Perpetuum.Zones.NpcSystem.Presences, for(), _flockConfigurationBuilderFactory(), DirectPresence(), CreateFlockConfigurationBuilder(), LoadFlocks()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, Perpetuum, IsBetween(), FromDelta(), GetHashCode(), return(), ToString()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByDefinition(), if(), HandleRequest()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), EnqueueMiningLog(), while(), Update(), Perpetuum.Zones

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, Log(), if(), ModifyRespawnMultiplier(), RespawnAllDeadNpcs(), NormalFlock(), CreateMemberInZone()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, using(), RobotTemplateDelete(), HandleRequest()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetDefaultPrice(), LoadPrices(), GetAveragePrice(), Factory(), Perpetuum.Items, GetAverageWorldPriceByComponents()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), GetInvite(), Perpetuum.Groups.Gangs, RemoveInvitesByGang(), foreach()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), EconomyInsuranceView(), Perpetuum.AdminTool.Views, OnLoaded(), InitializeComponent()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, OnConfirmClick(), InitializeComponent(), OnCancelClick(), ConfirmSqlWindow()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, foreach(), if(), CheckPlayersInRange(), PassiveHackingSAP(), UpdatePlayerScores(), CheckInactivePlayers()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckCombatState(), CheckActiveModules(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), IGangInviteService, GetInvites(), AddInvite(), Perpetuum.Groups.Gangs

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, if(), fixed(), Update(), while()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Start(), Stop(), Perpetuum.Threading.Process, IProcess

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, MissionDeliver(), if(), HandleRequest(), using()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnSpawned(), if(), OnUpdate()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, IState, _onUpdate(), Create(), _onExit(), _onEnter()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), Enter(), ToAggressorAI(), ToHomeAI()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, GetUnlockedNodes(), NodeUnlocked(), AddInfoToDictionary(), CachedTechTreeService()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), CorporationInviteReply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, Perpetuum.RequestHandlers.Characters, using(), if(), HandleRequest(), CharacterDelete()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, ActiveEnergyState(), EnergyStateFactory(), if(), foreach(), PBSArmorRepairerNode(), WarmUpEnergyState()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, AddKeyWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns(), if(), foreach(), using(), CleanEnvironmentFromLayers()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, if(), using()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), if(), return(), CreateUnit(), GetAllPublicDockingBases(), DockingBaseHelper()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Socials

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), IntrusionScannerAmmo(), if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateRequestHandler()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), PackagesView(), if(), InitializeComponent()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, ProximityProbeRemove, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, HandleRequest(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production, if(), using()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, if(), HasValue(), OnPropertyChanged(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 942 - "Entity (Community 942)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), IsDetected(), UpdateVisibility(), if(), GetThis(), CheckDeploymentAndThrow()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), DebugWarning(), DebugInfo(), Logger(), Perpetuum.Log, Exception()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, Discover(), catch(), UpnpSearcher(), foreach(), Exception(), if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, if(), foreach(), HandleRequest(), ChannelCreateForTerminals(), Perpetuum.RequestHandlers.Channels

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToAttackCombatDroneAI(), Enter(), Update(), ToRetreatCombatDroneAI()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetSave(), using(), SendAllPresetsToCharacter()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetDelete

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, GetProperties(), CreateEffect(), UpdateAllProperties(), ShieldHardenerModule()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, InitializeComponent(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnOkClick()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), FieldTerminalInfo, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), foreach(), if(), ExecuteHelper(), SetParameter(), Execute()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, BeamBuilder(), if(), WithDuration(), WithSourcePosition(), WithTargetPosition(), WithPosition()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick(), OnCancelClick(), AddTemplateRelationRowWindow()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, CoreFromEnergyWell(), FeedWithItems(), PBSActiveObjectAction(), GetDebugInfo(), ToDictionary()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), TryGetRobotFromZone(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, switch()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits(), GetDefinitionConfigDict(), Perpetuum.RequestHandlers, return(), HandleRequest()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdminCommand(), TryParseAdminCommand(), IsAdmin(), commandMethod(), Perpetuum.Services.Channels.ChatCommands

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, GetProfitingOwner(), if(), Perpetuum.Services.MarketEngine, Visit(), ProfitingOwnerSelector

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Identifier(), OfNullableInt(), Of(), Perpetuum.AdminTool.Editing

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, if(), ArtifactLootItems(), GenerateLoot()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores(), IHighScoreService, UpdateHighScore()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostMill, Perpetuum.Services.ProductionEngine, OutpostResearchLab, OutpostRefinery, OutpostRepair, OutpostPrototyper

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), SampleEnvironment(), Perpetuum.Zones.Environments, IEnvironmentHandler

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), CharacterWizardData(), LoadCwData(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), EconomyNicFlowView(), await(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, PerpetuumException(), HandleRequest(), if(), AccountBan(), Perpetuum.RequestHandlers.AdminTools

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDeconstruct(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead(), GetByTargetDefinition(), ComputeAmountOnDead()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), ToPlayerOrGetOwnerPlayer(), GetPlayer(), Perpetuum.Zones, SendMessageToPlayers(), GetPlayerOrThrow()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), OnTick(), Perpetuum.Zones.Effects, InvulnerableEffect, OnRemoved()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), Build(), IndustrialPrimaryLockSelectionStrategySelector()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), AnonymousDisposable(), Dispose(), Create(), Perpetuum.Threading

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if(), HandleRequest(), AccountOpenCreate()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Perpetuum.Data, Commit(), _onCommit(), InDoubt(), Rollback(), Prepare()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, ContainsKey(), Perpetuum.Collections, TryGetValue(), Contains(), CopyTo(), Clear()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, AccountUnban(), Perpetuum.RequestHandlers.AdminTools, if(), PerpetuumException(), HandleRequest()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountGet(), if(), PerpetuumException()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), CopyToClipboard(), ExportScriptViewModel(), SaveAs(), Perpetuum.AdminTool.Export

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), SparkHelper(), UnlockSpark(), if(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), if(), GetAllActivePresences(), HasActivePresence(), GetActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), AddNpcLootRowWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, CylinderIntersection(), LineOfSight(), for(), Perpetuum.Zones, GetAltitude(), LOSResult

### Community 833 - "Entity (Community 833)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, ItemShop(), GetAll(), CheckStanding(), PerpetuumException(), if(), UpdateGlobalPurchaseCount()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), if(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), IThreatManager, Remove()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), foreach()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository, Insert()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), if(), ArmorHardenerModule, SetupEffect()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, if(), ForceRemove(), GangInviteInfo(), Update()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), GetCurrentDayTime(), Subscribe(), Update(), Perpetuum.Services.Daytime, OnSubscribe()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, foreach(), ZoneDrawDecorEnvByDef, catch(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, return(), Position(), EntityDefaultOptions(), Perpetuum.EntityFramework, ToGenxyString()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, if(), HandleRequest(), CharacterGetProfiles(), foreach(), Perpetuum.RequestHandlers.Characters

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByCharacter(), ISparkTeleportRepository, Perpetuum.Services.Sparks.Teleports, GetCommon(), GetAllByDockingBase()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedPackageChanged(), OnTargetDefinitionIdChanged(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons, InitializeMaterialLists()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, for(), ZoneRestoreOriginalGamma, HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository(), GetAll(), Perpetuum.Robots.Fitting, Get(), Insert()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneItemShopList, PerpetuumException()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, ToCharacter(), if(), GetCharacterIDs(), foreach()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackers(), CreateFromRecord()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, HandleRequest(), catch(), foreach(), ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone

### Community 841 - "Entity (Community 841)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI(), ToAggressorAI()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, ILootService, Perpetuum.Services.Looting, GetIntrusionLootInfos(), GetFlockLootInfos(), GetNpcLootInfos()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateIntIDGenerator(), CreateLongIDGenerator(), IntIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, WriteSuccessLog(), MissionTargetInProgress(), if(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), PerpetuumException()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), if(), using()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers, LoadAccount(), SignInSteam()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetType(), TeleportDescriptionBuilder(), SetSourceTeleport(), SetSourceZone(), SetTargetTeleport(), SetTargetZone()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, SeasonDetailView(), while(), OnBackClick()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), Perpetuum.Zones.Effects, SetCorePerTick(), if(), CoTEffect

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, AddProperty(), AcceptVisitor(), OnApplyingEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Load(), Save(), Perpetuum.AdminTool.Settings, if(), AppSettingsStore

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileStrongholdTeleport(), VisitMobileTeleport(), VisitMobileWorldTeleport(), VisitTeleport(), Perpetuum.Zones.Teleporting

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, DamageToPlantOnArea(), ClearPlantBlocking(), IsBlocked(), if(), IsPassable(), for()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportDelete()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, PBSSetReimburseInfo, HandleRequest(), if(), Perpetuum.RequestHandlers, using()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), Perpetuum.IO, MoveLayerFile(), CreatePath(), CreateLayerPath()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, Update(), foreach(), TimerList, Add()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcSetSafeSpawnPoint, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, Perpetuum.Groups.Corporations, values(), if(), BuildCommand(), CorporationTransactionLogger

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), Perpetuum.Items, AddProperty(), Initialize(), ServerWideEpBooster

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), DeleteAllRegistered(), if(), foreach(), CorporationDocument(), CorporationDocumentConfig()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles, HandleRequest()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), using(), PopRelic(), if(), incrementLifeSpan(), SetAlive()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, if(), foreach(), SettingsLoader(), LoadSettingsFromFile(), Perpetuum.Common

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, HandleRequest(), switch(), return(), GetMyKillReports

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone, if(), ZoneForceDeconstruct, HandleRequest()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, FromDictionary(), WithIDGenerator(), Factory(), action(), SetHomeRange(), Perpetuum.Zones.NpcSystem.Flocks

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder(), Build(), CombatPrimaryLockSelectionStrategySelector(), WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 901 - "Entity (Community 901)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, foreach(), GetInsurancePrice(), if(), InsuranceBuy(), InsuraceFacility(), return()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, InsertAveragePrice(), IsVisible(), GetAveragePriceByMarket(), CreateCollector(), GetBaseEid()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), if()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), using(), Perpetuum, for(), action()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), ChangeQueue, Add(), Clear(), Perpetuum.AdminTool.Editing

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), Perpetuum.Modules, if(), foreach(), NeuralyzerModule()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), DoTerraform(), Perpetuum.Zones.Terrains.Terraforming, TerrainDegradeOperation(), Prepare()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), ProcessNpcThreats(), if(), BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, Perpetuum.RequestHandlers, switch(), if(), BaseListFacilities(), HandleRequest()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangInvite()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Divide(), Average(), Perpetuum, Max(), Min(), DivideTicks()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), Perpetuum.RequestHandlers, using(), ProximityProbeRegisterSet(), HandleRequest()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, foreach(), if(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), DefaultZoneUnitReader()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), PollAnswer

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants, if()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, if(), TryCreate(), Perpetuum, RegisterCreator()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, if(), for(), GoodiePack, ToDictionary()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairModule(), ArmorRepairerBaseModule(), UpdateProperty(), AcceptVisitor(), Perpetuum.Modules, AddProperty()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, OnPropertyChanged(), NewSeason(), NavigateToSeason(), LoadAsync(), catch(), ShowPackagesPanel()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, CharacterCheckNick(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), catch()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), AccountDelete(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, UpdatePlayerVisibility(), AcceptVisitor(), OnUnitsFound(), ProximityProbe, Perpetuum.Zones.ProximityProbes, GetNoticedUnits()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices(), GetGroupInfos()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, if(), ItemShopList(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Convert(), ConvertBack(), EnumIntConverter, if(), Perpetuum.AdminTool.Common

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, foreach(), using(), TechTreeResearch

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AcceptVisitor(), OnError(), AddProperty(), Perpetuum.Modules, ModifyValueByReactorRadiation(), OnAction()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, OnSpawning(), ExpireWave(), CheckReinforcements(), if(), DoBeams(), DoSpawning()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), HasDuplicatePointTypes(), foreach(), if(), RemoveResearchCost(), RemoveEnablerExtension()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, if(), AutoMarketView(), OnFirstLoaded(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), GetBossInfoByFlockID(), if(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, if(), LoginWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, PwdBox_PasswordChanged()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), ScoringModeOption(), OnPropertyChanged(), foreach(), if(), ActivityTypeOption()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, CorporationSearch, if(), HandleRequest(), PerpetuumException()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), ItemRepairer, Perpetuum.Items, foreach(), Repair()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), GetArtifacts(), GetArtifactLoots(), IArtifactReader

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Insert(), Delete(), Perpetuum.Zones.ZoneEntityRepositories, DefaultZoneUnitRepository()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, using(), HandleRequest(), if(), MissionReset()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, ChannelManager(), if(), UpdateChannel(), foreach(), LeaveChannel(), DiscordIntegrationMessage()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, IAccountRepository, Get(), Perpetuum.Accounting, GetBySteamId(), GetAccessLevel()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, GangRepository(), InsertMember(), if(), foreach(), NotImplementedException(), PerpetuumException()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, GetUnlockedNodes(), AddInfoToDictionary(), ITechTreeService, NodeUnlocked()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, IIPAddressesProvider, DnsAddresses(), GatewayAddresses(), Open.Nat.Utils, UnicastAddresses()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onCompleted(), AnonymousObserver(), _onError(), _onNext()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), OnNameChanged(), OnItemCountChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, using(), HandleRequest(), TakeTransportAssignment(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), foreach(), catch()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, GetInfos(), Perpetuum.Services.Looting, Generate(), foreach(), CompositeLootGenerator()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, AddEffect(), IZoneEffectHandler, RemoveEffect(), OnEnterZone()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Delete(), Update(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitRepository, Insert()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, if(), IntrusionSAPGetItemInfo

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), AddPresence(), CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, IPresenceManager

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, CanApplyEffect(), AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), OnError()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, BaseGetMyItems()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, for(), ReadMissionInProgressByRecord(), if(), foreach(), switch(), FindMyStructure()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Clear(), Contains(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Remove()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Check(), Perpetuum, if(), Argument()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, TransferItems(), SetOffer(), GetItems(), SendFinishCommand(), Factory()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode, HandleRequest(), if()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, OnGathererMaterial(), CalculateEp(), if(), GathererModule(), Perpetuum.Modules

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), ProduceDirection(), LevelTerraformingOperation()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, IsActivePresence(), INpcPresence, SetActivePresence(), DeactivatePresence()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Create(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), AccountConfirmEmail(), PerpetuumException()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), HandleRequest(), foreach(), CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddWithStack(), if(), foreach(), AddMany(), Perpetuum.Services.Looting

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy(), if(), HandleRequest()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Perpetuum.Zones, GetNameByZoneId(), Get(), ZoneStorage

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionStart(), if(), using()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), MarketGetDefinitionAveragePrice(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), foreach(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, BuildConnectionString(), if(), Perpetuum.AdminTool.Settings

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Create(), Perpetuum.Services.Channels.ChatCommands

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, TradeRetractOffer(), Perpetuum.RequestHandlers.Trades, HandleRequest(), lock()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, HandleRequest(), Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), HandleRequest(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, GetDynamicTemplateDefinition(), IsDefinitionDynamic(), OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), HandleRequest(), CorporationTransfer, Perpetuum.RequestHandlers.Corporations

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), Perpetuum.Host.Requests, HandleRequest(), IRequestHandler

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Build(), UnitPropertiesUpdatePacketBuilder(), foreach(), Perpetuum.Units

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, ZoneKillNPlants, HandleRequest(), if()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, using(), HandleRequest(), RobotTemplateBuild()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, if(), HandleRequest()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), CanRefresh(), OnOrderTypeFilterChanged(), if(), foreach()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, SetKeepAlive(), catch(), fixed()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorLock, using(), HandleRequest()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateSessions(), UpdateUnits(), if(), foreach(), MeasureUpdate()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, HandleRequest(), TransportAssignmentSubmit, using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), SelectActiveRobot(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), LimitedBoxContainer, Perpetuum.Containers, if()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), Perpetuum.Reactive, Observer, Dispose(), OnError()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), IntrusionEnabler(), Perpetuum.RequestHandlers.Intrusion, foreach()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Create(), Perpetuum.Containers, CheckDockedState(), IContainerAccessChecker, switch()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSAPSubmitItem

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, lock(), ProcessDamage(), OnRequipUnit(), if(), DamageProcessor()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, CreateBeam(), using(), OnAction(), Perpetuum.Modules.Terraforming, ConsumeAmmo()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, if(), WriteLog(), foreach(), AddLogEntry(), ContainerLogger()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), using(), StackSelection, Perpetuum.RequestHandlers

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, Log(), DelegateLogger(), _logger()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Grid, Size(), Perpetuum.Collections.Spatial

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), ZoneCopyGroundType(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), if(), EntityFactory(), Perpetuum.EntityFramework

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, return(), if(), foreach(), CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, IN(), LoadCloneExtendedAsync(), LoadAsync(), for()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ToItem(), MaterialInfo, ItemInfo()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, return(), SetDecor(), catch(), DecorHandler(), if()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadMembersAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), TrashItems, HandleRequest(), Perpetuum.RequestHandlers

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailOpen

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, _formater(), Format(), DelegateLogEventFormatter()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), CheckGlobalLimit(), RemoveFromContainer(), ToDictionary(), Perpetuum.Services.ItemShop

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), Perpetuum.Zones, ZoneExtensions, FindContainerOrThrow(), foreach()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), foreach(), GenerateTerritoryDictionary()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, if(), AdminCommandRouter(), WriteLogToDb(), TryInvokeCommand(), ParseAdminCommand()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Multiply(), Perpetuum.Zones.NpcSystem.ThreatManaging, Threat()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Dock, using(), Perpetuum.RequestHandlers.Zone

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), RandomCalibrationProgram(), SetComponents(), foreach(), CollectComponentsFromMission()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Perpetuum.Services.ExtensionService, Remove(), ICharacterExtensions, Get()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetCharacterDefaultExtensions(), GetEnablerExtensions(), if(), GetAllRaceExtensions(), ExtensionReader()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), AddProperty(), GangModule()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, FindClosestWalkable(), Find(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, Update(), RunTask(), FindNextRoamingPosition()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString(), DirectPresenceConfiguration()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition(), ToAggressorAI(), Update()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteApplication, HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToString()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), HandleRequest(), CorporationHangarFolderSectionCreate(), Perpetuum.RequestHandlers.Corporations

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, GetOrThrow(), GetContainersWithItems(), Container

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), Perpetuum.Services.Relay, if(), Update()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetNodes(), GetGroupInfos(), ITechTreeInfoService, Perpetuum.Services.TechTree

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree, GetNodes()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, RequestStarterRobot, HandleRequest(), using()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), ProductionCancel(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), AlarmSwitch(), RegisteredPlayer(), OnPeriodOver(), if()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), EnableSelfTeleport(), Perpetuum.RequestHandlers

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), ExtensionCategoryList(), HandleRequest()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), if(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, if(), BuildCommand(), Perpetuum.Accounting.Characters

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): StackTo.cs, StackTo, foreach(), catch(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, using(), ProductionScaleComponentsAmount(), HandleRequest()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), AreaBombDeployer(), CanDeploy(), Perpetuum.Deployers

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), using(), ProductionResearch(), Perpetuum.RequestHandlers.Production

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, CheckSlope(), UpdateSlopeByArea(), for(), SlopeLayer(), UpdateSlope()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams, if()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, ProximityProbeSetName()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, using()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, foreach(), CheckEnablerEffect(), DoExtractMinerals(), DrillerModule(), if()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), DetectionModule(), AddProperty(), Perpetuum.Modules.EffectModules

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, if(), toDictionary(), TrackedMail

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage(), GetEffect(), HandleMessage()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, LoadFromGenxy(), RebuildSlots(), PopulatePicks(), foreach(), if()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMulti()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty(), if(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), HandleRequest(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, while(), Query(), foreach(), for()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load(), CachedRobotTemplateReader()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, RobotSetup(), foreach(), if()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, CharacterSearch, HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), MineralScanResultUploadFromItem

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Perpetuum.RequestHandlers.Zone, if(), UseItemVisitor(), Visit()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Artifact(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, GetStrongholdTargets(), StrongholdTeleportTargetHelper()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): Layer.cs, Layer(), for(), OnUpdated(), OnAreaUpdated(), OnUpdating()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, if(), OnMineralScanned()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact(), IArtifactRepository

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Generate(), IsPassable(), while(), Perpetuum.Zones.Terrains, Build()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), if(), CustomRiftConfig(), CustomRiftConfigReader(), GetById()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, CorporationRename(), using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), CompositeArtifactReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), foreach(), Update(), return(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSampleEnvironment

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangInfo()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, HandleRequest(), ZoneNpcFlockDelete(), using(), Perpetuum.RequestHandlers.Zone

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), ToString(), Perpetuum, FromLength(), GetHashCode()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, if()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Perpetuum.Players, Build(), Packet()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, SelectSpawnPosition(), UndockSpawnPositionSelector, Visit()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), builder(), Perpetuum.Builders, AnonymousBuilder()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailOpen

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, if(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), DefaultPropertyModifierReader, GetByDefinition(), Perpetuum.Items

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Enter(), Update()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, GetByPresence()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, CharacterList(), HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, CharacterSetAvatar

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, switch(), Log(), ColoredConsoleLogger(), Perpetuum.Log.Loggers

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), PrintDebug(), foreach(), GetLootItems(), if()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, UpdateControlInfoWithinRange(), for(), if(), ProcessCircleHardEdge(), using()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, for(), IsValidPosition(), if(), Perpetuum.Zones.Terrains

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType(), ITerrain

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSampleDecorEnvironment, using()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory(), ExtensionHistory()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionSpawnCPRG

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), ToDictionary(), if(), Perpetuum.EntityFramework

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, if(), foreach(), catch(), StopProcess(), ProcessManager()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), Perpetuum.Zones.Training.Reward, GetAllRewards(), TrainingRewardRepository()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, IsPassed(), if(), GlobalTimer()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), GetIntrusionMySitesLog, if(), Perpetuum.RequestHandlers.Intrusion

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, DateTimeOffset(), Clear(), Perpetuum, foreach(), HandleRemovedCacheItem()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState(), CheckContainerType(), CheckFieldTerminalRange(), CheckPvpState()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), HandleRequest(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, using(), MailMoveToFolder, HandleRequest()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, Perpetuum.Zones.Terrains, CopyAreaToByteArray(), CopyFromStreamToArea()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs, if()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, CharacterCreditService, GetCredit()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), Perpetuum.RequestHandlers.Zone, JumpAnywhere(), HandleRequest()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy, HandleRequest(), using()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), Init(), ProductionComponent(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, if(), Shutdown(), OnStartup()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, if(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelLeave()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), CachedRobotTemplateReader(), Init(), Perpetuum.Items.Templates

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, IsRelated(), foreach(), AddEffectModifier(), CalculateValue()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, if(), ProductionInsuranceDelete(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, InactiveAI()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views, ExportScriptWindow()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, return(), SaveToDb(), if(), foreach(), PBSEnergyWell()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, Initialize(), NpcEgg, OnSummonSuccess()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), GetWinnerCorporationEid(), if(), OnDead(), AppendTopScoresToPacket()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationForceInfo, using()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), if(), LoadItemOrThrow(), PerpetuumException(), Perpetuum.Items.Helpers

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, NpcLootRepository(), LoadAllAsync(), Perpetuum.AdminTool.Loot, while()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToDictionary(), ToString(), VolunteerCEO, Perpetuum.Groups.Corporations

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, HandleRequest(), MissionAdminTake(), using(), Perpetuum.RequestHandlers.Missions

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerUpdated(), INotifyLayerUpdated, LayerAreaUpdated(), Perpetuum.Zones.Terrains

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, if(), switch(), ItemPropertyModifier(), Modify(), Create()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, GetRandomPos(), CheckResult(), Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete, using()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), InvokeAsync(), using(), GetWebResponse(), if()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, foreach(), Update()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, Build(), WithDefinition(), SetID(), With(), FlockConfigurationBuilder()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, ChangeModule(), HandleRequest(), using()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Perpetuum.Bootstrapper.Modules, RelicsModule, if(), Load()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, CorporationVoteSetTopic, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), if(), CanUse(), GenxyException(), switch()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, ZoneMakeGotoXY(), foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), WarmUpenergyState(), PBSFacilityUpgradeNode(), ActiveEnergyState(), EnergyStateFactory()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, foreach(), Perpetuum.Log.Loggers, CompositeLogger(), Log()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnConnectionCreated(), OnSave(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), Init()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, if(), ItemCountOnZone(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach(), HandleRequest()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), using(), while(), new(), if()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), Visit(), PriceCalculator(), ItemPriceHelper(), if()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, LoadMaterials(), GetMaterialInfo(), MaterialHelper()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), Enter(), ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), OneTileScannerAmmo, Perpetuum.Zones.Scanning.Ammos, if()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), Perpetuum.Services.Standing, GetStanding(), GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), PlayerMoveChecker(), if(), Dispose(), catch()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, MassMailSend, using(), HandleRequest()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), DoRefresh(), ArtifactRefresher, Perpetuum.Services

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, RedeemableItemList(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), EjectCargo(), IsHostile(), Kill(), IndustrialTurret()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, Perpetuum.Services.Social, ToDictionary(), ToString(), FriendInfo()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, using(), HandleRequest()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStartFacility(), OnPBSStopFacility(), catch(), using()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), Perpetuum.Accounting, ToDictionary(), Account

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), GenerateDeliveryHelpers(), DeliverMissionByRequest(), DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, CharacterIsOnline(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), ZoneUploadScanResult(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), catch(), Perpetuum, LogExceptions()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), WriteChar(), WriteHexInteger(), GenxyWriter(), for()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), AddSetMemberViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), UnlockedSpark(), if(), Perpetuum.Services.Sparks

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, MissionStartFromZone(), using(), HandleRequest()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, HandleRequest(), if()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using(), PBSSetBaseDeconstruct

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), if(), PerpetuumException(), NotImplementedException(), CreateFromRecord()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, if(), HandleRequest(), AccountCreate()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, Build()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), Perpetuum.RequestHandlers, GoodiePackRedeem(), using()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), return(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage(), TryGetValidPosition()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), using(), CorporationPayOut, Perpetuum.RequestHandlers.Corporations

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), GetRifts, Perpetuum.RequestHandlers.Zone, if()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetAltitude(), return(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetValue()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), CorporationHangarSetName, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSiteSetEffectBonus, using()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, if(), return(), for(), ToEnumerable(), GetNames()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, ToEnumerable(), return(), while()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), MassMail, ToSimpleDictionary(), Perpetuum.Services.Mail

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages, if(), HandleRequest()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), PBSObjectSaver(), Perpetuum.Zones.PBS, if()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, CorporationMyStandings(), if(), HandleRequest()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, HandleRequest(), ZoneClearLayer, switch(), Perpetuum.RequestHandlers.Zone

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): Channel.cs, GetMember(), SendToAll(), SendToOne(), if(), Channel()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), _converter(), Convert(), Perpetuum.Converters

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, HandleRequest(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers, GetZoneInfo()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), PvpRiftSpawnPositionFinder(), FindSpawnPosition(), RiftManager(), SpawnRift()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketInsertStats

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, MissionSpotPlace, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, EpForActivityDailyLog, foreach(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), Perpetuum.Wallets, OnCommited(), Wallet(), GetBalance()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), ChannelCreate(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, Update(), ToActiveAI(), TurretAI()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, LoadAllAsync(), FlockSummary

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionResolveTest(), if()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), AddProperty(), Perpetuum.Modules, ApplyMiningAmountModifier(), CalculateValue()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), if()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), RedeemableItemActivate(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), ProductionReprocess(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentCancel, using()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Production, ProductionHistory

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), OnAction(), AddProperty(), Perpetuum.Modules, AcceptVisitor()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, IZoneManager, Perpetuum.Zones, GetPlayer(), ZoneManager, TryGetPlayer()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), GetTargetsByPosition(), FieldEccmEffectGenerator(), if(), ApplyFieldEffect()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, GetValueByPlantType(), switch(), ApplyEffectModifiers()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, IBeamService, Clear(), Add()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, Builder(), TransactionLogEvent

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): SessionID.cs, if(), GetHashCode(), ToString(), Perpetuum.Services.Sessions, int()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetConnectionWeight

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarLogClear, HandleRequest()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), Perpetuum.RequestHandlers, TransferData(), HandleRequest()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), ITeleportStrategy, ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, Deploy(), GateDeployer(), CheckBlockingAndThrow()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), AutoMarketStatisticsViewModel(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, FindNextRoamingPosition(), FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, Perpetuum.AdminTool.Economy, LoadAutoMarketRowsAsync(), var(), while(), LoadCategoryRowsAsync()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), PresenceManager(), if(), CreatePresence(), AddPresence()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), RefreshThreat(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, HandleOffensivePVPCheck(), ScanItems(), BuildScanResultPacket(), ItemScannerModule()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, Perpetuum.RequestHandlers, AddNews, HandleRequest(), using()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), EffectPacketBuilder(), Perpetuum.Zones.Effects, if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationHangarFolderSectionDelete()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), RobotEmpty, HandleRequest(), Perpetuum.RequestHandlers

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), GetNews

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, Perpetuum.Services.Seasons, RecordActivity(), ISeasonService, OnCharacterLogin()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, GetStaticZoneEffects(), catch(), Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Perpetuum.Threading.Process, Stop(), if(), Start()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRefine()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), AggressiveBehavior(), switch(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), CharacterSetNote, Perpetuum.RequestHandlers.Characters, if()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), catch(), if(), Init(), using()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), Perpetuum, if(), foreach()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Unpack(), Perpetuum.Items, ItemUnpacker, Visit()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawBeam

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminListAll()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), MissionGetOptions(), if(), Perpetuum.RequestHandlers.Missions

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, HandleRequest(), if(), Ping, Perpetuum.RequestHandlers

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), UpdateNews, Perpetuum.RequestHandlers, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), Contains(), Perpetuum.Collections, GetEnumerator()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), GangInviteService(), Start(), if(), AddInvite()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller(), GetMessage(), NpcMessage()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, ExtensionTest(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, Perpetuum.Zones.Training, UseItem(), TrainingKillSwitch, if()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), HandleRequest(), SignOut, Perpetuum.RequestHandlers

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, ForceStanding(), HandleRequest()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Perpetuum, GetRandomPosition(), GetCenter(), Ground()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), FiniteStateMachine, Perpetuum.StateMachines, ChangeState()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, SendStateToClient()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToString(), ExtensionInfo(), ToDictionary()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), MarketStateRequestHandler(), GetMarketState(), Perpetuum.RequestHandlers.Markets

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, Perpetuum.Services.Social, if(), GetCharacterSocial()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), ExtensionFreeLockedEp(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, BaseGetInfo()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate, HandleRequest(), if()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, Perpetuum.Zones.Artifacts, GetLootItemBuilder(), IArtifactLoot, ArtifactLoot()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, switch(), Factory(), GetOrAddCorporation(), Perpetuum.Groups.Corporations, HandleCorporationCommand()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), if(), OnPropertyChanged(), TryAdd(), catch()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, LootInfo(), Gift(), Open()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, if(), ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), AcceptVisitor(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), GetBlockingHeight(), return(), CheckConsistency(), PlantRule()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionRepair()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using(), RemoveMissionStructure

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, using(), GiftOpen(), HandleRequest()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, GetInfos(), Perpetuum.Services.Looting, NullLootGenerator, Generate()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Build(), Create(), Validate(), ToDictionary()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), SparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), BaseSelect, HandleRequest(), Perpetuum.RequestHandlers

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), RelicLoot(), GetLootItemBuilder(), if(), RelicLootGenerator()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), RobotTemplateRelationRepository(), while()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, WallHealerDeployer(), InitMedicine(), return(), DecreaseMedicineAmount(), if()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), OnUpdate(), PBSActiveObjectAction(), Perpetuum.Zones.PBS, PBSActiveObject()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), GetThis(), CreateInfoDictionaryForProximityProbe(), if(), GetVisibleUnits()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, ToString(), randomQuantity(), ToDictionary(), Perpetuum.Items, GetHashCode()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), HandleRequest(), MailDeleteFolder, Perpetuum.RequestHandlers.Mails

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), MissionArtifactGenerator(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos(), HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), PollGet

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, CorporationHangarLogSet, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), Perpetuum.Robots.Fitting, Insert(), Delete(), if()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Perpetuum.Items, Activate(), CalibrationCapsuleRecord()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Scanner(), Factory(), Perpetuum.Zones.Scanning.Scanners

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDocumentDelete

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, if(), PBSFeedableInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Create(), return(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), MarketTaxChange, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MassMailDelete

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, OnValidate(), ToDictionary(), OnBuild(), Perpetuum.Items.Templates, CreateFromDictionary()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), MissionAbort(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnAmountChanged(), OnCreateSellOrdersChanged()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), Perpetuum.Robots.Fitting, CorporationFittingPresetRepository()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Convert(), InverseBoolConverter, ConvertBack(), Perpetuum.AdminTool.Common

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CreateDeployableItem(), PerpetuumException(), if(), Perpetuum.Deployers, CanDeploy()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTargetProduction()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, HandleMessage(), DiscordIntegrationHandler(), if(), Perpetuum.Services.EventServices.EventProcessors

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionReset, HandleRequest()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), ArgumentNullException(), Open.Nat.Utils, IsNotNull(), IsTrue()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, ConvertBack(), Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), HandleRequest(), if(), Perpetuum.RequestHandlers.Standings

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationGetDelegates

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, using(), Perpetuum.RequestHandlers.Corporations

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), Reprocessor(), ReprocessQuery(), RealMaxSlotsPerCharacter(), if()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Activate(), ToDictionary(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting, AcceptVisitor()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, NullMovement, Update(), Start()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, Perpetuum.Zones.Blobs, UpdateBlob(), ApplyBlobPenalty()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), MineralLayerVisitor, LayerVisitor

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), if(), OnFlockRemoved(), InterzoneRoamingPresence(), InterzonePresence()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, AcceptVisitor(), OnAction(), Perpetuum.Modules.EffectModules, CanApplyEffect(), OnStateChanged()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, ITaggable, Tag(), GetTagger()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), GetHashCode(), CompareTo(), Perpetuum.Zones.NpcSystem.AI

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), if(), AddWeight(), GetHashCode(), WriteLog()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, Initialize(), RemoteControlledUnit, AddProperty()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Enter(), Update(), ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService, Update(), DoGiveExtensionPointsToAccounts()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Perpetuum.Zones.Artifacts, Artifact(), ToString()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, _onNext(), WeatherMonitor(), WeatherEventListener()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationSetColor

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), GetTargetsByPosition(), if(), FieldReactorStabilizerEffectGenerator()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), if(), Dispose(), Init(), EPBonusEventService()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, BuildCommand(), AccountTransactionLogger, Perpetuum.Accounting

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), Perpetuum.Accounting, AccountTransactionLogEvent()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), return(), Perpetuum, if()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest, switch()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), GetEnumerator(), Remove(), LazyDictionary()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), Perpetuum.Modules, AddProperty(), OnAction()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages, ToString()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), if(), foreach(), Effect()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, ToDictionary(), MarketTaxChangeLogEvent()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), foreach(), if()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), ItemSupply(), GetSuppliedItem(), if()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoSet()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), Perpetuum.RequestHandlers.Extensions, foreach(), HandleRequest()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, LoadEnvironmentSql(), Perpetuum.Zones.Environments, ConvertTilesToList(), EntityEnvironmentDescription()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), CreateMessageToClient()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant(), IPlantHarvester

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), HasFreeSlot(), Perpetuum.Services.Sessions

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentContainerInfo

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfo

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, TradeCancel(), HandleRequest()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), if(), return(), Set()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AddProperty(), CalculateValue(), GeoScannerAmmo()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, TryAdd(), OnPropertyChanged(), catch(), if()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, IfNotExistsInsert(), DeclareIdVar()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, AddDebugInfoToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, IsPresenceInSpawningState(), Update(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, catch(), SetStatus(), foreach(), if()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), MissionListRunning(), Perpetuum.RequestHandlers.Missions

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, ISparkExtensionsReader

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), CombatDrone(), IsHostile(), IsCommandBotPrimaryLock()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), LockHostile(), if(), IsHostile()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), AlarmStart, Perpetuum.RequestHandlers.Zone

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), ISessionManager, Perpetuum.Services.Sessions, Get()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), HighScore(), SendHighScoreToPlayer(), CreateHighScoreFromRecord()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning, HandleRequest()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportToZoneObject

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningAmmo(), MiningCycleTimeModifierProperty(), if()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, SignIn(), LoadAccount(), Perpetuum.RequestHandlers

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, Perpetuum.Services.Insurance, ToDictionary()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), TechTreeGroupInfo, Perpetuum.Services.TechTree

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, GetAvailablePoints(), AddAvailablePointsToDictionary(), UpdatePoints()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), DrawEntriesOnBitmap(), foreach(), if()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), ProcessCreditPayments(), AccountCreditHandler(), if()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceRoleHistory

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Log(), Dispose(), BufferedLogger()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage, ToXml()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage(), ToXml(), Open.Nat.Upnp.Messages.Requests

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorAdd()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), ItemTemplate(), if(), OnBuild()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create(), IMineralNodeGeneratorFactory

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Perpetuum.Items.Templates, OnValidate(), Create()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots(), DrawResultOnBitmap()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, RechargeCore(), ICoreRecharger

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Characters, _characterFactory()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, ConvertTo(), IConvertible

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, AnonymousDisposable(), _dispose(), Perpetuum.Threading

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, OnAction(), switch(), OnRepair(), if()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), Get(), CreateRobotFittingPresetFromRecord(), DeleteById()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks, using()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, GetJoinChannelData(), foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterTransactionHistory

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Perpetuum.Builders, Build()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, IsMember(), if()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, CalculateValue(), InfoProperty()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Paint(), Perpetuum.Items

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), VolunteerCEORepository(), GetAll(), if()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), if(), GetExpiredVolunteers(), VolunteerCEOService()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, GetEnums, HandleRequest()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, HandleRequest(), ProductionRepairQuery(), Perpetuum.RequestHandlers.Production

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSetInsurance

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), ProductionResearchQuery(), Perpetuum.RequestHandlers.Production

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, _onSubscribe(), AnonymousObservable()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, DefaultItemPropertyModifiers(), GetPropertyModifiers()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Combine(), Perpetuum.Items.Extensions

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, ChannelListAll(), HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultAlliances()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, MarketListFacilities(), HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), MissionArtifactReader()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePBSTest

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), if(), catch()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterGetNote, HandleRequest()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), Perpetuum.EntityFramework, IDynamicProperty

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), if(), GetEnumerator(), NotOfTypeHolder()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), GetCapacityInfo(), ToDictionary(), IsEnoughCapacity()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), DrawRamp(), for(), foreach()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Diagonal(), Position(), Contains()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), Perpetuum.Deployers, GetDeployerItemDefinition()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), catch()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, if(), Clear(), OnPropertyChanging()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetState()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException(), using()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, GetTargets(), Perpetuum.Zones.Effects

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), GetNextID(), Perpetuum.IDGenerators

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, Perpetuum.IDGenerators, IIDGenerator, GetNextID()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), Perpetuum.Zones.CombatLogs, CombatLogHelper()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Factory(), Stop(), Update()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), MineralExtractor(), for(), if()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses, if()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, Perpetuum.Services.Trading, ToDictionary(), GetTradeInfo()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations(), HandleRequest()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), if(), WriteLog(), ReturnToHomePosition()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, using(), foreach(), HandleRequest()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), EpForActivityLogger, Perpetuum.Accounting

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), CreateAndAddFlock(), DoStrictDefinitionFlocks(), if()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), Perpetuum.AdminTool.Editing, ChangeApplier()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, ToSql(), RawSqlChange()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeDeleteChanges(), ComputeChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), CreatePortMappingRequestMessage()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, AllianceDescription, ToDictionary()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), Perpetuum.Services.Daytime, GameTimeObserver()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters(), if()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages, if()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), Perpetuum, return()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), DoNextRound(), Perpetuum.Services.ProductionEngine

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), EndMassProduction(), return(), foreach()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, GoodiePackList(), HandleRequest()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), GetModifiers(), Perpetuum.Modules, Init()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), return(), if(), GetByLevel()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), if(), OnAction(), Perpetuum.Zones.PBS

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAllByAccount(), ICharacterProfileRepository

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketSetState()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, DataRecordStepper(), IDataRecordStepper, Perpetuum.Data

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader, GetAll()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, catch(), for(), TestOne()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), using(), OnGathererMaterial(), foreach()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), FreeRoamingPathFinder(), Node(), if()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), FleeAI(), foreach(), if()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), ProductionComponentsList(), Perpetuum.RequestHandlers.Production

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetMyInfo

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, Perpetuum.Robots.Fitting, DeleteById()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode, HandleRequest()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, IRobotTemplateRepository, DeleteByID()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionReloadCache()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, GetResearchLevels()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), WriteLog(), AttackHostile(), ToInactiveAI()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), Perpetuum.Services.Looting, PinToString()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, Perpetuum.AdminTool.NewRobot, if(), LoadChassisBonusesAsync(), RobotTemplateRelationData()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, CategoryFlagsNode, ContainsOrEquals(), ParentOf()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), if(), return(), NormalRoamingPathFinder()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailList

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, OnBuild(), Perpetuum.Items.Templates, foreach(), if()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetBlockTrades

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, SparkList(), HandleRequest()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Factory(), Collect(), Perpetuum.Services.ProductionEngine, if()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionLog()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, ProximityProbeDeployer(), CreateDeployableItem(), Perpetuum.Zones.ProximityProbes

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Perpetuum.Log, Format()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Build(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), GetProbability(), OnTargetScanned(), OnAction()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, if(), CreateAndConfigureRcu()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), PBSDeployer(), Perpetuum.Zones.PBS

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, if(), PBSEgg(), DoSummon(), SetStartCore()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, ServerShutDownCancel(), HandleRequest()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), GetWithItems(), if(), ContainerHelper()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadFromClone()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), Perpetuum.Services.Weather, CreateUpdatePacket(), getWeatherState()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, return(), if()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, Perpetuum.Groups.Corporations, ToDictionary()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetContainer(), SetCorporation()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, Perpetuum.Data, if(), foreach()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), ConfigOnlyAllowAdmins(), if(), Perpetuum.Services.Relay

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelMyList()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), PbsModule

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, if(), using(), return(), EconomyRepository()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow(), if()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, UseItem(), Perpetuum.Zones

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), ICombatLogSaver, Perpetuum.Zones.CombatLogs

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), Perpetuum.Zones.Beams, BeamPacketBuilder()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter, WriteRobotPrices()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, GetCommandByText(), Commands()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnDispose(), Create(), OnNext(), OnCompleted()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), NeutralBehavior(), Behavior()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), Perpetuum.Zones.Movements, Start(), foreach()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), Perpetuum.AdminTool.NewRobot, StripPartRefKeys(), RawSqlChange()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), GetAllByCorporation(), ToDictionary(), ConvertTo()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadAllPackagesAsync(), LoadSeasonUsageAsync()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService, Update()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), ExplosionRadiusProperty(), AddProperty(), if()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarClose()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Get(), foreach(), CreateSparkFromRecord(), Perpetuum.Services.Sparks

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if(), OnUnitTileChanged()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), foreach()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), Perpetuum.Zones, foreach()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateArmorByPercentage(), OnPropertyChanging(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), ICorePumpHandler, AddToDictionary(), Perpetuum.Zones.PBS

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, ToDictionary(), HighScore()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), foreach(), if(), GetZone()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentConfig()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, catch(), GetDictionary()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), ArgumentOutOfRangeException(), catch(), TimeoutException()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), Open.Nat.Upnp, GetNode()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, return(), CompareTo(), AddThreat()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionGetInsurance, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), if(), foreach(), Trade()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), HarvestLogHandler(), foreach(), WriteHarvestLogToSql()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, if(), Reset(), Perpetuum.Timers, Update()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), Perpetuum.Bootstrapper.Modules, SeasonModule

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), CompareTo(), AddIndustrialValue()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), PseudoThreatManager(), CleanExpiredThreats(), foreach()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary(), SafeSpawnPoint

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Extension(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), HandleRequest_old()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), ILayerAction, Perpetuum.Zones.Terrains

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Stop(), Perpetuum.Host, Update()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), OnAddItemClick(), Perpetuum.AdminTool.Views

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), MiningLogHandler(), WriteMiningLogToSql(), foreach()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountList()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetPassword()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Build(), Perpetuum.Robots, GetOrThrow()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, GetCommands, Perpetuum.RequestHandlers, HandleRequest()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), Perpetuum.Services.ProductionEngine, ProductionRefreshInfo

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, using(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionGetPauseTime

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), if(), ZoneEnvironmentHandler(), for()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), Perpetuum.AdminTool.Data, catch()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, foreach(), GetArtifacts(), switch()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, BuildPacket()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessReceivedRawData(), OnProcessOutputPacketData(), Perpetuum.Network, for()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinList()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.40
Nodes (5): IState.cs, Enter(), Exit(), Update(), AnonymousState()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, IRequest, Perpetuum.Host.Requests

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Perpetuum, Find()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onCompleted(), _onRollback()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, Perpetuum, CombineHashCodes(), return()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), if(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), using(), NewItemRepository(), while()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), ContainerAccessChecker(), CheckAccess(), Visit()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), Remove(), Perpetuum, ToInsertString()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelKick()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetCredit

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), foreach(), ArtifactLootItems()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), SparkExtension, Perpetuum.Services.Sparks

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner, Scan()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, LockingTimeProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SendProgressToPlayer(), SpecimenProcessingSAP(), if()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, ServerShutDownState(), HandleRequest()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeList()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, FreshNewsCount, HandleRequest(), Perpetuum.RequestHandlers

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, Perpetuum.Zones.Terrains, OnUpdating(), for(), if()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, LoadAccount(), HandleRequest(), Perpetuum.RequestHandlers, SignInRequestHandler()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, GetRandom(), Add(), Perpetuum.Collections, WeightedCollection

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, if(), while(), Perpetuum.AdminTool.Entities, BuildRoots()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NotImplementedException(), NpcReinforcements(), GetNextPresence(), for()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), Update()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, GetObjectData(), ArgumentNullException(), if()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), AmmoProperty(), Perpetuum.Items.Ammos

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, ProductionDecalibration(), DistortionMultiplier()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), foreach(), if(), GetResearchLevel()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds(), GenerateArtifacts(), foreach()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), if(), foreach(), ProductionDataAccess()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Build(), Perpetuum.Builders

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), LongIDGenerator, Perpetuum.IDGenerators

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, HandleRequest(), ZoneListPresences, Perpetuum.RequestHandlers.Zone

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationApply()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), DefaultLogEventFormatter, Perpetuum.Log.Formatters, Format()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), catch(), if(), foreach()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), TotalOut(), OnIsLoadingChanged(), foreach()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentUnmonitor, HandleRequest()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetDefaults()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountGetTransactionHistory()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), Perpetuum.Units, TagHelper

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), SendWelcomeMail(), SendMail(), if()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), DeliverMissionByTargetList(), foreach(), LookUpContainerForMissionDeliverItems()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters(), HandleRequest()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), EffectModule(), OnApplyingEffect(), SetupEffect()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, DecorCategoryList, HandleRequest()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionForceEnd()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), ToAttackCombatDroneAI(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), CharacterCreate(), PerpetuumException()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), BuildInsert(), RawSqlChange()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), OnPropertyChanged(), if()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TargetMostHated(), TrySetPrimaryLock(), if()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), GetProductInfos(), Perpetuum.Accounting

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), NPCCheckCondition

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), if(), IndustrialTarget()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, if(), UpdateStatus(), catch()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), if(), foreach()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), if(), catch()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Update(), Start()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, CreateArtifactScanner(), if(), Perpetuum.Zones.Artifacts.Scanners

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), CorePumpHandler(), if()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), AddProperty(), ConfirmRetreat()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), ExcavatorModule()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), ScorcherModule(), if()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), Perpetuum.Groups.Gangs, foreach()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), AddReactorInfo(), if()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, CoreRecharger, Perpetuum.Units

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator(), Update()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, ZoneFixPBS, HandleRequest()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), if(), HomingAI()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), if(), WriteLog()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, WriteToStream(), TryGetOptionalPropertiesForLooting()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, Equals(), GenxyString(), if()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Perpetuum.Players, Update(), while()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), CreateMessageToClient(), using()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, QueueSave(), if(), OnPropertyChanged()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), RoamingState(), if()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Log(), Warning()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), if(), OnUnitVisibilityUpdated()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), ApplyEffectToTargets(), SetupEffect()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), foreach(), if()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition(), GetSpawnPosition()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), switch(), if()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), EnvironmentalEffectHandler(), if()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), WriteNPCStateAnnouncerLog(), if()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), NewRobotRepository(), while()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), MissionFilter(), if()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), if(), SensorJammerModule()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), CreateBeam(), ConstructionModule()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), SensorDampenerModule(), if()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), if(), OnEffectRemoved()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), SendDayTimeNotification(), RefreshCurrentDayTime()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel(), Perpetuum.Services.Channels

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), DynamicProperty(), OnPropertyChanged()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, if(), DateTimeRange(), Equals()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), ProductionComponentCollector(), Visit()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateTeleportColumn, HandleRequest()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), Enlist(), InDoubt()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), Perpetuum.Robots, foreach()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), _chatLoggerFactory(), GetChatLogger()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), ModuleProperty(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), Coin(), CreateUniversalCoin()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, for(), if(), foreach()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), if(), CreateNewSteamAccount()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), if(), PerpetuumException()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), if(), SendPacketToGang()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), Flush(), OnFlushing()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, Perpetuum.AdminTool.ViewModels, ConfirmSqlViewModel()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), AppendTo(), VisitTerrainLock()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), Visit(), AddScannedItem()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, AddError(), Dispose()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, if(), foreach()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Perpetuum.Services.MissionEngine.MissionStructures, Generate()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveLog(), SaveToDb(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), PerpetuumException(), ItemShopEntry()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), WriteLog(), EscortIndustrialDroneAI()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), if(), ExtensionRemoveLevel()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), foreach(), if()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, HandleRequest(), GetItemSummary

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, action(), ShiftedConsumerTimer(), IsPassed()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), if(), ConvertFromString()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, WeatherInfo(), ToString(), if()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), if(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), IsInLineOfSight(), OnDebugLOS()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), foreach(), if()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), foreach(), RobotTemplate()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), foreach(), if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), if(), PerpetuumException()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), if(), PersistentArtifactGenerator()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), if(), PerpetuumException()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), BarrierInfo(), CalculateBarrier()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), RandomWalkableAroundPositionFinder(), for()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSetInfo

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), if(), AppendPartStats()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, RetreatIndustrialDroneAI(), if(), WriteLog()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), foreach(), OnIsLoadingChanged()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), WriteLog(), RetreatCombatDroneAI()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, IntervalLayerSaver(), if(), SaveLayer()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), Perpetuum.EntityFramework, RandomIDGenerator

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), if(), GetRobotInfo()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, IMarketInfoService, Perpetuum.Services.MarketEngine

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), SensorBoosterModule(), AddProperty()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Equals(), Perpetuum.Comparers

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), CorporationData(), Select()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), if(), AddEffectModifier()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), PerpetuumException(), ExtensionResetCharacter()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), CellCoord(), if()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), if(), QuadTree()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), foreach(), ReprocessSessionMember()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, NatDeviceNotFoundException(), Open.Nat.Exceptions

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), if(), Perpetuum.Zones.Teleporting

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, while(), Clear(), if()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer(), InitStateMachine()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, AddItemTradeInfo(), Visit(), TradeItem()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), if(), FindHostiles()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), RobotInventoryTemplate(), OnValidate()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RiftsModule

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), WebberModule(), OnError()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, BlockingFlags.cs, BlockingFlags.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): Perpetuum.PathFinders, PathFinderNodeType.cs, PathFinderNodeType.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectType.cs, EffectType.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Settings, ApplyMode.cs, ApplyMode.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): TradeState.cs, Perpetuum.Services.Trading, TradeState.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 1.00
Nodes (3): ZoneExitType.cs, Perpetuum.Zones, ZoneExitType.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2407 - "Entity (Community 2407)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2406 - "Entity (Community 2406)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2414 - "Entity (Community 2414)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, Perpetuum.Zones.Scanning, MaterialProbeType.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): LockType.cs, Perpetuum.Zones.Locking, LockType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, Faction.cs, Faction.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Log, LogType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2606 - "Entity (Community 2606)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): BeamType.cs, BeamType.cs, Perpetuum.ExportedTypes

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2697 - "File (Community 2697)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Services.TechTree

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

