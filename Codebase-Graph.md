# Graph Report - src  (2026-11-16)

## Summary
- 20764 nodes · 35071 edges · 2741 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ListContainer` - 3 edges
2. `UnstackAmount` - 3 edges
3. `UnpackItems` - 3 edges
4. `RemoveModule` - 3 edges
5. `TrashItems` - 3 edges
6. `ILootItemRepository` - 3 edges
7. `RelocateItems` - 3 edges
8. `LootItemRepository` - 3 edges
9. `SeasonRepository` - 3 edges
10. `IWeatherService` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, IsDevModeEnabled(), GiveItem(), UnlockAllEP(), Unknown(), ZoneSetTilesSyndicate(), ZoneSetTilesNPCRoaming(), ZoneUnlockLayers() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, ActualMassProperty(), AcceptVisitor(), Build(), ApplyEffectPropertyModifiers(), ApplyPvPEffect(), Perpetuum.Units (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, FilterUnwantedComponents(), FilterParticipants(), TryAdvanceTargetGroup(), ToString(), AddToSelectedPlantMinerals(), AddToSelectedMinerals(), AddToSelectedLocations() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, GetPublicContainer(), GetPrivateCorporationOrThrow(), GetIdByEid(), TechTreeNodeUnlocked(), SetAllExtensionLevel(), SubtractFromWallet(), CorporationWallet() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, UpdatePlayerVisibility(), UpdateCorporationOnZone(), ApplyInvulnerableEffect(), AcceptVisitor(), IsStandingMatch(), IsInSameCorporation(), IsInDefaultCorporation() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, SubmitItemRandomTarget(), SetTargetPosition_RandomTarget(), SpawnItemRandomTarget(), Scale(), ResolveMissionStructureLocations(), foreach() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, if(), HasRole(), CorporationLoggerFactory(), CheckMaxMemberCountAndThrowIfFailed(), ListPreviousAliases(), IsMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, foreach(), Create(), lock(), IsInLootRange(), Increase() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, GetCurrentProgress(), foreach(), GetArtifactType(), HarvestPlantEventInfo(), GetPosition(), GetRange() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, return(), ReadValueAsString(), ReadEscapedString(), ReadDoubleBytes(), if(), ParseArea() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, walletFactory(), UnlockEpAndReset(), GetLockedEpByCharacters(), GetLockedEpByAccount(), GetEpBonusFromSubscription(), GetEpBonusFromEvent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleGetLayer(), HandleGangDoodle(), HandleDeployItem(), HandleControlCommand(), Stop(), Start(), HandleReleaseLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, ScanMineralRandomTarget(), ScanMineralMissionTarget(), MassproduceMissionTarget(), LootRandomTarget(), KillDefinitionMissionTarget(), ItemSupplyRandomTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, CheckPrimaryQuantityAndThrow(), CheckIfLinksAreScaled(), CheckMineralAsPrimaryDefinition(), GetSourceTargetForSecondaryDefinition(), GetSourceTargetForSecondaryAndSolve(), GetArtifactFromPool(), foreach() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetAdditiveComponentForTime(), GetAdditiveComponent(), GetAdditiveComponentForPoints(), PBSCalibrationProgramForgeFacility(), KeepAlive(), PBSResearchKitForgeFacility() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, return(), RecordToRoleHistoryEntry(), RemoveInvite(), InviteCycle(), InitCorporationLeave(), Start() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, OnPBSEggRemoved(), PBSConnection(), OnPBSObjectDeployed(), IsUnitOrEggOwnedByCorp(), IsOfflineOnReinforce(), IsPBSInRange(), IsPlaceableOutsideOfBase() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, EnqueueNextRoundProduction(), AddPBSDockingBase(), CalculateEp(), CheckTargetDefinitionAndThrowIfFailed(), AbortProductionsForOneCharacter(), PrototypeQuery(), PrototypeStart() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnershipInfo(), GetMessageChangeLog(), GetOwnerRefundMultiplier(), InsertIntrusionSiteMessageLog(), GetSAPInfoDictionary(), HandleTakeOver(), GetSiteOwner() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, AdvanceTarget_ItemSupply(), AdvanceTarget_DockIn(), AdvanceTarget_FindArtifact(), AdvanceTarget_FetchItem(), AddToInsertList(), AdvanceTarget_KillDefinition(), AdvanceTarget_LockUnit() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, GetReinforceDetails(), ForceDailyOffset(), GetReinforceCounterMax(), foreach(), SetReinforceOffset(), SetReinforceCounter() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, while(), GetRequiredStandings(), GetRequiredExtensions(), GetRequiredMissions(), GetLocation(), GetIssuerById(), GetGeoscanDocumentByMineral() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_use_itemsupply(), Visit_MissionTarget_submit_item(), Visit_MissionTarget_summon_npc_egg(), Visit_MissionTarget_teleport(), Visit_MissionTarget_massproduce(), Visit_MissionTarget_kill_definition(), Visit_MissionTarget_lock_unit() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, Visit(), StoreTax(), ToDictionary(), SendMarketItemBoughtMessage(), PerpetuumException(), PrepareItemForSale(), Perpetuum.Services.MarketEngine (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, ModifyConstructionLevel(), IsVisible(), OnDead(), OnLoadFromDb(), OnDockingBaseDeployed(), OnInsertToDb() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, IsWithinOrEqualRange(), IsValid(), IsTileChange(), IsNeighbouring2DInt(), PointF(), OffsetInDirection(), Perpetuum.Zones (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, using(), Update(), AmmoHandlerState(), ActiveState(), AmmoLoadState(), ITimedModuleState (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, UpdateVisibilityOf(), Perpetuum.Robots, ToDictionary(), Robot(), EmptyRobot(), CreateComponents(), ComputeHeight() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, AddStaticInfoDictionary(), AddParticipantsToInfo(), WriteSuccessLogToSqlAllTargets(), WriteSuccessLogFirstEntry(), WriteParticipant(), WriteFailure(), TrySnapToPeviousMissionStructureTarget() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, OnReceived(), OnProcessOutputRawData(), OnDataReceived(), OnDisconnected(), SendMessage(), Session() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetDouble(), GetFieldType(), GetFloat(), Perpetuum.Tests.Fakes.Data, Read(), for() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, GetInConnectionsMax(), foreach(), GetConnections(), GetConnectionByObject(), WriteLog(), Visit() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, SplitMessage(), SendObjectiveCompleteMail(), SendFinalStandingsMail(), SendTierUnlockMail(), ActivityTypeName(), AnnounceLeaderboard() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, MarkObjectiveBonusAwarded(), MarkLeaderboardDelivered(), InvalidOperationException(), TryMarkAnnouncementMailSent(), season_tier_claims(), SetSeasonActive(), GetObjectives() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, action(), CreateBlockingMap(), CreateMineralBitmaps(), CreateMineralsToNormalizedBitmap(), CreateIslandMaskMap(), CreateStructuresMap(), CreateWallMap() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, CopyMyPrimaryDefinitionToTarget(), AcceptVisitor(), AddParametersToArchive(), DeleteByStrucureEid(), CountTypeOnZone(), CreateTargetInProgress(), IsTargetNameTaken() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, CreateCalibratedLine(), CheckOwner(), CountLinesForCharacter(), ExtractCalibrationProgram(), DecreaseRounds(), DeleteById(), DeleteAllByFacilityEid() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, Exists(), DockIn(), DockingBase(), GetItemShop(), GetMarket(), GetDockingBaseDetails() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateFinalMaterialMultiplier(), DecalibrateLine(), catch(), CreateWithRandomEID(), GetAdditiveComponentForTime(), EndProduction(), GetAdditiveComponentForMaterial() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, ShouldFlee(), switch(), OnUnitTileChanged(), OnTileChanged(), OnUnitLockStateChanged(), OnPropertyChanged(), OnEffectChanged() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, IsHostileFor(), IncrementUsage(), if(), IsExcluded(), SetTarget(), SetDespawnTime() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendPoint(), AppendObject(), AppendDouble(), AppendBool(), PeekLong(), PeekByte(), PeekInt() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, CheckIntrusionStartTimeAsync(), catch(), InformPlayersOnZone(), InformAllPlayers(), if(), InsertProductionLog(), InsertIntrusionEffectLog() (+22 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, DisableFacility(), CollectProductionLevel(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), ToDictionary(), SendMessageToProductionEngineOnConnection() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities, ProductionFacility(), GetPercentageFromAdditiveComponent(), GetFacilityPoint(), GetMaterialExtensionBonus(), GetFacilityBonus() (+21 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ScanContainerMissionTarget(), ScanUnitMissionTarget(), ScanMineralMissionTarget(), LootItemMissionTarget(), KillDefinitionMissionTarget(), LockUnitMissionTarget() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, PerpetuumException(), Perpetuum.Services.MissionEngine.TransportAssignments, ManualDeliverTransportAssignment(), GetTransportStorageEid(), GetCountInfo(), GetByContainer(), GetAverageTimeInPast20Days() (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, GetLock(), CancelLock(), foreach(), AddLock(), RemoveLock(), ProcessNewLocks() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, cast(), NotImplementedException(), MarketOrderRepository(), IMarketOrderRepository, Insert(), values() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnDead(), ICharactersRegistered, IsRegistered(), Init(), UpdateVisibility(), UpdatePlayerVisibility(), SendUpdateToAllPossibleMembers() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, WriteFQLog(), using(), while(), LogGenxyException(), HandleMoveForward(), if(), catch() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, catch(), AddToFinishedMissions(), AdvanceBonusInGang(), ProcessOneAdvancedTarget(), NpcGotKilledInAway(), ProcessAdvamcementForOneTarget() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeUpdate(), SendNodeDead(), return(), SendNodeDeployed(), IPBSReinforceHandler, IPBSFeedable (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, GetInfoDictionaryForMember(), DeleteVote(), foreach(), Get(), SendInsuranceList(), PayOut(), Perpetuum.Groups.Corporations (+19 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetEntryOwner(), GetBulletinList(), GetBulletinEntries(), CountEntries(), BulletinHandler, BulletinExists() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, SetMemberRole(), PinnedAnnouncement(), SessionOnCharacterSelected(), SessionOnCharacterDeselected(), DiscordPayload, CreateChannel(), DeleteChannel() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnUnitDead(), OnSessionStopped(), OnGangMemberRemoved(), OnGangDisbanded(), OnConnectionAccepted(), OnGangCreate(), AddUnit() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetAmountByType(), DeleteViewerByDocumentId(), foreach(), GenerateResultFromDocuments(), if(), GetSingleDocumentFromSql() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, EndProduction(), CancelProduction(), CreateWithRandomEID(), CalculatePrototypeTimeSeconds(), GetTimeExtensionBonus(), GetMaterialExtensionBonus() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCorporation(), Get(), GetCacheKey(), WriteValueToDb(), SetExtension(), SetExtensions(), PerpetuumException() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertIntList(), ConvertExpandoObject(), ConvertGenxyString(), GenxyConverter(), Perpetuum.GenXY, HasValue(), CreateDoubleConverter() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Container.cs, Perpetuum.Containers, OnDeleteFromDb(), OnSaveToDb(), TraverseForStructureRootEid(), UnstackItem(), ToDictionary(), SetItemName() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, while(), PerpetuumException(), if(), Log(), LookUpSecondaryDefinition(), TryCopyQuantityFromPrimaryLink(), TryCopyDefinitionFromPrimaryLinkedTarget() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, CalculateDurationSeconds(), GetRunningProductionsByFacilityAndCharacter(), GetResultingAmount(), GetCorporationPaidProductionsByCharacter(), GetCorporationPaidProductionsByFacililtyAndCharacter(), GetReservedItems(), Perpetuum.Services.ProductionEngine (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, IntrusionCorporationScore(), GetWinnerCorporationEid(), IncrementPlayerScore(), IncrementNpcScore(), IncrementScore(), GetCorporationScores(), AddToZone() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, CommunicateAggression(), AnnouceRespawn(), AnnounceDisappearance(), AnnounceServerWide(), HandleBossOutpostAggro(), Equals() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnRecurrenceGapDaysChanged(), OnIsRecurringChanged(), OnNameChanged(), OnEndTimeTextChanged(), RemoveTierRow(), SeasonWizardViewModel(), TryParseHHmm() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, AcceptVisitor(), TryAcceptVisitor(), GetOrLoadParentEntity(), ClearChildren(), EnlistTransaction(), GetFullTree(), AddManyChild() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, OnSelectedTabIndexChanged(), OnObjectiveFilterChanged(), OnObjectivePropertyChanged(), OnIsExportingChanged(), RemoveLeaderboardReward(), QueueSaveTier(), QueueActivityRateSave() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, SetSpeedHigh(), ProcessPlants(), ResetState(), ScanZone(), while(), GetNextArea() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnRemovedFromZone(), OnEnterZone(), OnInsertToDb(), OnOnlineStatusChanged(), OnConnectionDeleted(), if() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IsLockValidTarget(), IndustrialAI(), GetValidLocks(), foreach(), if(), RunModules() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, MissionBonus(), MissionInProgressCollector(), Perpetuum.Services.MissionEngine.AdministratorObjects, PerpetuumException(), GetRunningMissionsInfo(), GetMissionInProgressCollector(), GetOrAddMissionBonus() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfZero_int_passes_on_non_zero(), ThrowIfZero_int_throws_on_zero(), ThrowIfZero_long_throws_on_zero(), ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfNullOrEmpty_rejects_null_and_empty() (+16 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, GetPrimaryHostile(), FindNewAttackPosition(), FillModuleActivators(), FindNewAttackPositionAsync(), foreach(), WriteLog(), Update() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, AddChild(), AcceptVisitor(), Update(), UpdateRelatedProperties(), UpdateAllProperties(), IsUsedSlot(), GetPropertyModifier() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, while(), TryGetLinkedTargetOrderForContainer(), SubmitItemToKiosk(), SignalParticipationByLocking(), TryGetLinkedTargetOrder(), Factory(), CurrentTargetsByType() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DoAction(), CheckAccuracy(), AddProperty(), DealDamageToPosition(), GenerateHeat(), if() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, IsKeepDistance(), IsAnySpotWithin(), InitPoints(), MakeASnapshot(), switch(), PlaceOneType() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, CreateChannel(), Announcement(), KickOrBan(), IChannelManager, GetPublicChannels(), JoinChannel() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, OnEnter(), IsValidSpawnPosition(), NullRoamingState(), IsInRange(), SpawnFlocks(), Update() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetVoteEntries(), GetMyOpenVotes(), EvaluateVote(), GetVote(), VoteHandler, VoteEntry (+15 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, Update(), OnUpdated(), SetValue(), Perpetuum.Zones.Terrains.Materials.Minerals, DecreaseValue(), GetValue() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ToDictionary(), switch(), OnUpdateProperty(), Perpetuum.Modules, SendAmmoUpdatePacketToPlayer(), InitAmmo(), GenerateHeat() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, UnsubscribeLayerUpdatedEvents(), TileUpdateInfo(), IntersectsWith(), Dispose(), foreach(), if() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, CancelProduction(), CalculateNominalResearchTimeSeconds(), GetTimeExtensionBonus(), GetMaterialExtensionBonus(), GetSlotExtensionBonus(), GetFacilityInfo(), GetCharacterNominalResearchTimeSecondsWithLevelDifference() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, select(), RemoveAll(), Perpetuum.Services.Insurance, LoadInsurancePrices(), GetInsurancePrice(), GetInsurance(), GetCorporationInsurances() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, catch(), AcceptVisitor(), AddItem(), AddLogEntry(), ReloadItems(), Perpetuum.Groups.Corporations, OnInsertToDb() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, PBSEffectNode(), OnUpdateToDb(), OnUpdate(), OnWarmUpCycle(), foreach(), CollectCoreConsumption(), CreateActiveEnergyState() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyEffect(), AddInCombatWith(), RemoveInvulnerableEffect(), OnCombatEvent(), if(), Reload(), using() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFromRunningProductions(), EndProduction(), EmptyNextRoundProduction(), ForceEndProduction(), EndProductions(), AddToRunningProductions(), AddFacilityToCache() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, WriteAllBytes(), using(), ToString(), while(), MD5SUM(), GetFiles() (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades(), GetTrainingMarketEid(), HandleGetAveragePriceByMarket(), select(), Perpetuum.Services.MarketEngine (+14 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, ConstructionLevelChange(), AddToDictionary(), ModifyConstructionLevel(), IsConstructionUp(), IsNodeOrphaned(), lock(), Perpetuum.Zones.PBS (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, using(), UpdateExpiredMissions(), CacheRunningMissions(), catch(), foreach(), CheckBonusExpire(), AddMissionInProgress() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, ExportAsync(), foreach(), CollectPackageItemDefsAsync(), CollectSetMemberDefsAsync(), while(), return() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpRawCoreState(), VisitWarmUpState(), VisitActiveState(), Update(), VisitEnergyState(), GetCycleTimeMs(), CreateWarmUpEnergyState() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, AddDirectThreat(), SpreadAssistThreatToNpcs(), SendPacketToWitnessPlayers(), TryGetConstructionRadius(), KillAll(), IsPlaceableOutsideOfDockingbaseRange(), IsCoreFull() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), AcceptVisitor(), AddProperty(), while(), ToDictionary(), return(), StackToOrThrow() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, CommitAsync(), AutoMarketRepository(), ApplyPendingTranslationKeys(), ClearChanges(), EconomySinkRepository(), EconomyMoneySupplyRepository(), EconomyMarketHealthRepository() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Perpetuum.Services.MissionEngine.MissionTargets, CalculateReward(), GetRewardMultiplierByLevel(), Init(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget(), Visit_MissionTarget_RND_drill_mineral() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, BuildLayerUpdatePacket(), action(), areaAction(), UpdateNatureCube(), Perpetuum.Zones.Terrains, PutPlant(), UpdateAreaFromPacket() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, ResetMissionDataCache(), switch(), SetTriggeredMissions(), InitPossibleMinerals(), MissionDataCache(), InitMissionConstants(), InitMissionResolveInfos() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetEPData(), FreeLockedEp(), ExtensionSubscriptionStart(), GetActiveCharactersCount(), AddExtensionPointsSpent(), AddExtensionPoints() (+13 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), ToDictionary(), ToPrivateDictionary(), ToString(), TakeCollateral(), return(), SendDeliveryMessage() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, using(), ReadMissionInProgressByGuid(), RenumberDisplayOrders(), UpdateMissionStructure(), FindIndustrialMissionGuidWithConditions(), ArgumentOutOfRangeException(), catch() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ReturnToHomePosition(), IsValidAttackPosition(), return(), UpdateHostile(), WriteLog(), ToRetreatCombatDroneAI() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), TryCollectCoreConsumption(), ToDictionary(), SendNodeUpdate(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets, OnUpdateToDb() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, SetPrimaryLock(), UnsubscribeLockEvents(), SubscribeLockEvents(), Perpetuum.Robots, InitLockHander(), IsLocked() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): Channel.cs, switch(), ToDictionary(), SetTopic(), SetMember(), SetAdmin(), SetId(), SendMessageToAll() (+12 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, if(), HasFreeBandwidthFor(), Perpetuum.Zones.RemoteControl, OnRemoteChannelDeactivated(), GetRemoteChannelByEid(), CloseAllChannels() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_GetTicketSteamID(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketIssueTime(), HasSteamApp(), DateTime() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, action(), GetNewPlantRule(), foreach(), DamageWallOnTile(), GetBlockInfo(), Equals(), Perpetuum.Zones.Terrains (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, SetMember(), ToString(), ToDictionary(), Perpetuum.Groups.Gangs, if(), HasRole() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, Perpetuum.Services.MarketEngine, InsertGammaPlasmaOrders(), LoadDefaultMarketsToDictionary(), MarketHelper(), if(), GetMarketOrdersInfo() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, FieldContainer(), AddLoot(), Build(), CanRemoveIfEmpty(), SendLootListToLooters() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, InsertPBSLog(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), if(), WritePBSLog(), CheckRangeToOtherBases(), for() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): Mission.cs, CheckConsistency(), AcceptVisitor(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MatchStandingToLevel(), RandomMission(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, CalculateEp(), AcceptVisitor(), AddProperty(), switch(), using(), UpdateProperty() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, CreateActiveEnergyState(), AcceptVisitor(), IsGoodHighwayTarget(), GetConnectedHighwayTargets(), GetOutgoingLiveSegments(), GetDebugInfo(), ToDictionary() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, BuildMessage(), CheckActiveModules(), CheckPlayerState(), CheckContainer(), CheckFieldTerminalRange(), CheckContainerType() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToClient(), while(), SendToOnlineCharacters(), SendToCharacter(), SendByCorporationRole(), SendToAll() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, StackMany(), Repair(), Perpetuum.Items, SendErrorMessageToOwner(), Pack(), if() (+11 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, CanHandleMissionEvent(), AttachToNpc(), AddToDictionary(), AddDirectPresenceToPosition(), SendReportToMissionEngine(), Perpetuum.Services.MissionEngine.MissionTargets, SpawnNpcOnSuccess() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Perpetuum, Max(), Min(), Normalize(), LimitWithFalloff(), CosineInterpolate(), ToBool() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithOk(), WithEmpty(), WithException(), ToOnlineCharacters(), Send(), Factory(), Perpetuum (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, BuildPartItems(), SaveAsync(), OnCloneSourceChanged(), OnCloneLegChanged(), Perpetuum.AdminTool.ViewModels, InitializeAsync(), BuildSummary() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, WriteLog(), return(), if(), GetPrimaryTerrainLock(), Perpetuum.Zones.NpcSystem.AI, Exit() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToString(), ToDictionary(), SaveToDb(), Timeout(), SendUpdateToClient(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, UpdatePlayerState(), transaction(), using(), OnPlayerExitZone(), OnPlayerAddToZone(), IStrongholdPlayerStateManager (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, GetAll(), DeleteAll(), Get(), ILootItemRepository, IsEmpty() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, GetRandom(), AddConfigs(), foreach(), GetId(), UpdatePresence(), Update() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryLeg_Click(), PickCategoryMain_Click(), PickPrototypeAttribute_Click(), InitializeComponent(), Close(), PickAttributeHead_Click() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, CreateNode(), AcceptVisitor(), Update(), OnNodeUpdated(), RemoveNode(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), UpdateUnitVisibility(), ShouldFlee(), return(), Tag(), OnEnterZone(), IsHostileFor() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithPoints(), WithOverrideRelations(), WithSapDefinition(), StabilityAffectingEvent, IsSystemGenerated() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, WriteAllBytesAndMD5(), WriteAllLines(), ReadAllText(), Perpetuum.IO, ReadAllBytes(), ReadAllLines() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddDefinitionConfigAsync(), AddAggregateValuesAsync(), AddComponentsAsync(), AddBeamAssignmentAsync(), Perpetuum.AdminTool.Export, ExportAsync() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnHelper(), Update(), UnitDespawnStrategy(), TryReApplyDespawnEffect(), Perpetuum.Units, ToString() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, SetPlant(), UnHealPlant(), return(), IsWallInLastFewStates(), PlantInfo, Perpetuum.Zones.Terrains.Materials.Plants (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, Strip(), UpdateState(), WriteNPCStateAnnouncerLog(), switch(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage() (+10 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, LoadStorageEid(), LoadFacilityEidsFromActiveZones(), DeleteComponentFromSql(), DeleteAllComponentsFromSql(), CheckReprocessCondition() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Market.cs, SeasonActivityEvent(), PayOutToSeller(), RecordWeeklyRawMatPurchase(), return(), MarketTaxHelper(), IsPlayerControlledMarketTax(), Market() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetMaterialExtensionBonus(), GetAdditiveComponent(), GetDockingBase(), GetFacilityInfo(), Repair, RepairItems() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, if(), CalculateReward(), CollectStandingChanges(), foreach(), Perpetuum.Services.MissionEngine.Missions, MissionRewardCalculator() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Delete(), LoadTree(), Update(), Perpetuum.EntityFramework, GetFirstLevelChildrenByCategoryflags(), GetChildrenCount() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, HasPath(), for(), GetNeighbors(), foreach(), Backtrace(), AStarFinder() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Get(), GetAll(), GetByDefinition(), DeleteAll(), Update() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, WarmUpCycleWork(), ToWarmUpState(), ToActiveState(), PostCoreSubtract(), Enter(), ActiveCycleWork(), CoreUseHandler() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), SyncRemoteChannels(), UseRemoteChannel(), AddProperty(), AcceptVisitor(), RemoteControllerModule() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleCalibrationTemplateItem(), Perpetuum.RequestHandlers, using(), UseLotteryItem(), HandleRespecToken(), HandlePaint() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): Container.cs, Save(), RemoveItemOrThrow(), RemoveItem(), RelocateItems(), return(), ReloadItems(), GetItems() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), SnapshotFriendlyPositions(), ScoreCandidate(), RunModules(), SelectSupportTarget(), FindNewSupportPositionAsync(), Enter() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, CalculateSlopeByAltitude(), CalculateBufferOffset(), tileAction(), TerraformingOperation(), ProduceDirection(), TerraformingOperationVisitor, VisitLevelTerraformingOperation() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, ApplySelectedCategoryToCurrentRow(), OnSelectedCategoryNodeChanged(), OpenNewItemDialogAsync(), OnSelectedRowChanged(), OnIsLoadingChanged(), RemoveRow(), TryAddNew() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, NotifyPropertyChangedInvocatorAttribute(), MeansImplicitUseAttribute(), LocalizationRequiredAttribute(), HtmlElementAttributesAttribute(), HtmlAttributeValueAttribute(), UsedImplicitlyAttribute() (+9 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, SetPlantInfo(), RenewMaterial(), SetBlockInfo(), NatureCube(), ValidatePlants(), ValidateTile(), CleanPlantOnTile() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, IsAffectsAverage(), GetMarket(), GetValidModifyInfo(), if(), ReturnMarketItem(), MarketOrder() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder(), LootItem(), if(), Build(), Create() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, foreach(), ExpiringPresence(), DynamicPresenceExtended(), DynamicPresence(), RemoveFlock(), ResetDynamicDespawnTimer() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, if(), OreNpcSpawner(), GetNextWave(), CleanupAllAttackers(), CheckReinforcements() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Perpetuum.Services.Relics.RelicManagers, MakeRelic(), GetNextRelicType(), if(), foreach(), FindRelicPosition() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, GetHashCode(), Perpetuum.Zones, foreach(), if(), PopulateNewSessionlessPlayers(), RemoveExpiredOrphansFromZone() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, IntrusionLootInfo(), GetIntrusionLootInfos(), if(), Init(), GetNpcLootInfos(), LootGeneratorItemInfo() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, SetRegistration(), UpdateValidUntil(), WriteBody(), UpdateOwnerToSql(), SetBody(), Perpetuum.Groups.Corporations, ReadBody() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, EmitState(), Exit(), Enter(), CollectCoreConsumption(), PBSEffectSupplier, OnEnterZone() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetSpawnPosition(), GetBehavior(), foreach(), GetHomePosition(), FlockFactory(), switch(), RemoveAllMembersFromZone() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Update(), Start(), SendRunningMissionListAsync(), RunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, SendRunningMissionList() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, Save(), Perpetuum.Services.MissionEngine, GetTerminalSpotsFromZone(), Init(), LoadByZoneId(), CountSelectableByType(), SetSelectableSpotAmount() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_kill_definition(), Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_massproduce() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, Perpetuum.Zones.RemoteControl, using(), Save(), SetTurretType(), if(), catch() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, while(), Perpetuum.Modules, OnGathererMaterial(), using(), DoExtractMinerals(), CheckEnablerEffect() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, FastRandom(), for(), NextFloat(), NextBytes(), NextByte(), NextDouble() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), CreatePlantMap(), CreateAltitudeBitmap(), CreateMissionMapByLevels(), CreateAndSave(), DrawPixels(), DrawNpcFlocksOnGraphic() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, Perpetuum.Containers, IsDeleteAllowed(), GetItems(), OnDeleteFromDb(), VolumeWrapperContainer, SetItemName(), ToDictionary() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, UpdateProperty(), using(), AddProperty(), AcceptVisitor(), DrillMineralEventInfo(), ConsumeAmmo(), CreateBeam() (+8 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCommon(), foreach(), Get(), GetAllSparkTeleports(), Perpetuum.Services.Sparks.Teleports, GetCostFromSparkTeleports() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, A_reported_keyword_can_be_found_in_the_original_string(), A_keyword_no_list_could_have_predicted_is_reported(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), Every_rejected_keyword_is_reported_in_one_pass(), Absent_or_blank_input_reports_nothing(), An_unparseable_string_reports_nothing() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdate(), BuildInsertLeaderboardReward(), BuildInsertObjective(), BuildInsertTier(), BuildInsert(), BuildDeleteTier(), BuildDeleteObjective() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteLong(), WritePosition(), WriteString(), WriteToken(), WriteEscapedString(), WriteFloatBytes(), WriteInteger() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), foreach(), EntityRepository(), LoadAsync(), Load(), GetFirstLevelChildren_() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): Gate.cs, UseItem(), Rename(), ToDictionary(), Save(), IsVisible(), OnDamageTaken(), OnEnterZone() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, HandleRequest_real(), foreach(), GetSlopeFromBuffer(), HandleRequest(), CheckOneTileBySlope(), AreaTestProgramCodeSourceMethod(), CalculateSlopeByAltitude() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadAvgPointsPerDayAsync(), LoadActiveLast7DaysAsync(), LoadActivityRatesAsync(), LoadAllSeasonsAsync(), LoadParticipantCountAsync(), LoadLeaderboardRewardsAsync(), LoadObjectivesAsync() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, RunTestParallel(), LoadTerminalPositions(), MissionResolveTester(), Perpetuum.Services.MissionEngine, FlushInsertList(), catch() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, ApplyFieldEffect(), ApplyEffect(), AddProperty(), SetDespawnTime(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, for(), GetCurrentWeather(), GetNextWeather(), Update(), WeatherService(), WeatherInfo() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ExportTemplateAsync(), CanExport(), Discard(), Save(), TryAddNew(), RobotTemplatesViewModel(), ValidateGenxy() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Update(), Start(), return(), Stop(), if(), GetFacilityAndCheckDocking() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Perpetuum.Services.Relics, MakeRelic(), GetRelicListDictionary(), IsSpawnTooClose(), IsValidPos(), Start(), RollNextSpawnTime() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, switch(), PerpetuumException(), SendSparksList(), ResetSparks(), GetSpark(), GetUnlockedSpark(), IsSparkUnlocked() (+7 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, BuildAndAddToZone(), GetPosition(), GetLifeSpan(), AbstractRelic, RemoveFromZone(), UpdatePlayerVisibility(), ToDebugDictionary() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, GetNpcName(), HandleMessage(), GetStateMessage(), GetNpcDef(), BuildTopicFromState(), Abbreviate(), BuildChatAnnouncement() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, Clamp(), AllowAscii(), AllowExtras(), RemoveSpecialCharacters(), IsNickAllowedForPlayers(), Perpetuum (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, for(), Any(), return(), if(), Perpetuum.Zones.Terrains, LayerTypeFlags() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), LoadDefinitionConfigs(), Perpetuum.EntityFramework, LoadAll(), Init(), GetAll() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), QueueSave(), ReloadAsync(), RecalculateNowAsync(), LoadAsync(), OnIsLoadingChanged() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByType(), ProcessNewEffects(), RemoveEffectByToken(), RemoveEffectsByCategory(), Perpetuum.Zones.Effects, GetEffectsByCategory(), GetEffectByToken() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, RemoveUserUnit(), RemoveUnit(), UpdateDefaultUnit(), IZoneUnitService, Perpetuum.Zones.ZoneEntityRepositories (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithDurationModifier(), WithCorporationEid(), SetType(), WithCorePerTick(), WithRadiusModifier(), WithToken(), WithTargetSelector() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, CreatePacketHeader(), Packet(), if(), CombatLogPacket(), AppendInt(), AppendByte() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), AddProperty(), BlobEmissionModulatorModule(), if(), CalculateValue(), BlobEmissionRadiusProperty() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, SpawnRandomFlock(), RandomFlockSpawner(), RandomPresence(), RemoveFlock(), foreach(), for() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, foreach(), CleanupAllAttackers(), FindSpawnPosition(), ExpireWave(), CheckReinforcements(), CheckMessage() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, SetDespawnTime(), SetCooldownInterval(), ApplyEffect(), AcceptVisitor() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnSaveClick(), OnDiscardClick(), OnReloadClick(), OnNewClick(), InitializeComponent(), if() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, SuggestNextPresenceId(), ResolvePresenceName(), ResolveEntityName(), SaveAll(), MatchesFilter(), catch(), FlocksViewModel() (+7 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository, USING(), public(), INSERT(), for(), LeaderboardEntryRow() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, if(), GetAllByCharacter(), HasMembers(), GetAllChannelNamesByCharacter(), Get(), Delete() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnDataContextChanged(), foreach(), OnAddKeyClick(), InitializeComponent(), OnAddLanguageClick(), while(), OnVmPropertyChanged() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.14
Nodes (14): Area.cs, AddBorder(), FromRectangle(), ContainsInInnerCircle(), ForEachXY(), ToString(), Position(), Point() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, RedeemableItem(), GetMyRedeemableItems(), ListGoodiePacks(), LoadRedeemableItemById(), Perpetuum.Services.Relay, GetNonRedeemedCampaignIds(), SetRedeemed() (+6 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Init(), foreach(), GetSummonerPlayer(), if(), for(), Perpetuum.Zones.NpcSystem.Presences (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, if(), BlurTerraformingOperation(), GetTerraformingOperation(), CreateBeam(), ConsumeAmmo(), SimpleTileTerraformingOperation() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, Start(), InvalidOperationException(), PerpetuumBootstrapper, Perpetuum.Bootstrapper, Init(), WaitForStop(), switch() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RenameSet(), ReloadAsync(), RemoveThreshold(), RemoveMember(), AddThreshold(), AddMember(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, if(), GenerateName(), FieldTerminal(), GetPublicContainer(), GetFieldTerminalInfo(), SendInfoToCharacter() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, foreach(), CreateStandingInfoFromRecord(), DeleteNeutralStandings(), Delete(), StandingRepository, Perpetuum.Services.Standing (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), NormalizeNoise(), MineralNodeGeneratorBase(), switch(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, KeepOutDist(), GenerateNoise() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, IsFreelancerCorporation(), GetFreelancerCorporation(), GetDockingBaseEid(), GetDockingBase(), if(), switch() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsCorporationMember(), GetCharacterMembers(), GetOrThrow(), if(), GetByCorporation(), Create() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetSourceRange(), SetId(), SetLandingSpot(), SetListable(), SetDescription(), SelectTypeByZones(), Factory() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetStandingsList(), CreateStandingsHolder(), GetReputationFor(), GetStandingLogs(), AddMany(), TryGetStanding(), ReloadStandingForCharacter() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, for(), CategoryFlagsMask(), Perpetuum.AdminTool.ViewModels, ModuleData, OnLegDefinitionChanged(), OnHeadDefinitionChanged(), OnChassisDefinitionChanged() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), ToAggressorAI(), IsValidCoverPosition(), SelectScreenFriendly(), Point(), Perpetuum.Zones.NpcSystem.AI, FindScreenPath() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetID(), GetEP(), GetByNameFromDB(), GetFaction(), GetByIDFromDB(), Perpetuum.Services.Relics (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), Position(), RelicSpawnInfo(), RelicSpawnInfoReader(), Perpetuum.Services.Relics, HasPosition() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), TryGet(), Perpetuum.EntityFramework, GetByName(), GetOrThrow(), if() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, foreach(), InitCollection(), if(), GetEffects(), OnEnterZone(), ZoneEffectHandler() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, ToString(), while(), for(), AStarFinderReusable, Backtrace(), TestPath() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetDefaultDockingBases(), GetDockingBase(), foreach(), GetItemShop(), Perpetuum.Units.DockingBases, GetTrainingDockingBase(), GetPublicCorporationHangarStorage() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnRowPropertyChanged(), catch(), MatchesFilter(), OnFilterTextChanged(), NpcLootViewModel(), SuggestNextDefinition(), ReloadAsync() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, GravelRepository(), GetAll(), GravelConfiguration(), GravelLayer(), foreach(), Update() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, ToString(), Perpetuum.PathFinders, RegisterDebugHandler(), return(), PathFinderNodePassableHandler(), FindPath() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnPresenceExpired(), IGrowingPresence, InitStateMachine(), LoadFlocks(), if(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, ApplyCurrentEffect(), ActiveEnergyState(), ActiveWork(), OnEffectChanged(), Init(), if(), OnApplyEffect() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonForceEnd(), SeasonAddRate(), SeasonDeactivate(), SeasonAddTier(), SeasonCreate(), SeasonAddObjective(), Perpetuum.Services.Channels.ChatCommands (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Timeout_is_propagated_to_the_command(), Perpetuum.Tests.Unit, The_default_timeout_is_thirty_seconds(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Parameters_are_passed_through_by_name(), ExecuteScalar_returns_the_first_column_of_the_first_row() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, MatchesFilter(), catch(), RobotTemplateRelationsViewModel(), TryAddNew(), SaveAll(), ResolveTemplateName(), RemoveSelected() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, UpdateDecorSql(), SpreadDecorDelete(), DeleteDecorSql(), DeleteDecor(), DecorObjectsToDictionary(), SampleDecorEnvironment() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, Perpetuum.Zones.Scanning.Results, if(), MoveToFolderById(), InsertOrThrow(), MineralScanResultRepository(), Get() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Egg.cs, AcceptVisitor(), Perpetuum.Zones.Eggs, ClearSummoners(), OnUpdate(), EndProgressBar(), Egg(), Validate() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, UpdateCleanDamages(), Perpetuum.Modules.Weapons, GetPropertyModifier(), ModifyOptimalRange(), Initialize() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, Init(), IEscalatingFlocksReader, if(), IEscalatingPresenceFlockSelector, GetMaxLevelForPresence(), GetByPresence() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, Get(), catch(), foreach(), Contains(), switch(), using(), Remove() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, PerpetuumException(), SetRole(), RemoveMember(), Perpetuum.Groups.Gangs, ChangeLeader(), if() (+6 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), SetAlive(), RemoveFromZone(), PopRelic(), SetLoots(), Perpetuum.Services.Relics (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, if(), GetVisibleArea(), ForceUpdateGrids(), foreach(), EnqueueNewUpdates(), DequeueNewUpdates() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToDictionary(), UpdateUsedComponents(), SpawnRequiredComponentsAdmin(), ToString(), CreateRefineResult(), ScaleComponents(), GetPrototypeDefinition() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadAllianceRaces(), GetPureCorporationFromAllianceByPostFix(), GetPureCorpsByAlliance(), IsAllianceDefault(), LoadAll(), GetCorporationName() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, CancelShutdown(), StateToDictionary(), StopShutDown(), StartShutdown(), SendToAll(), Perpetuum.Host (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), AcceptVisitor(), if(), IsBetterThanOther(), CalibrationProgram(), ToString() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, OnStateChanged(), RemoteCommandTranslatorModule(), SetupEffect(), Perpetuum.Modules.RemoteControl, OnAction(), AddProperty() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckActiveModules(), InRange(), while(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), CheckFieldTerminalRange() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, RemoveAt(), Contains(), Cancel(), IndexOf(), ExecuteNonQuery(), Dispose() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, foreach(), CanRefresh(), AddBasketItem(), catch(), EconomyMarketHealthViewModel(), RemoveBasketItem() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, OnFilterTextChanged(), MatchesFilter(), catch(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), PresencesViewModel() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfZero(), ThrowIfTrue(), ThrowIfNotNull(), return(), Perpetuum, ThrowIfFalse() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, if(), FixZ(), GetPassablePositionFromDb(), GetPosition(), GetZ(), Perpetuum.Zones (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, UpdatePseudoThreats(), SmartCreature(), foreach(), AddThreat(), CallingForHelp(), AddBodyPullThreat(), return() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetFirstLevelChildrenByOwner(), GetChildByDefinition(), CreateEntityFromRecord(), GetChildrenCount(), GetFirstLevelChildrenByCategoryflags(), LoadTree(), LoadRawTree() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, Silence_is_measured_from_the_last_received_data(), Silence_is_reported_against_a_threshold(), Receiving_data_resets_the_silence(), The_longest_gap_is_the_widest_interval_between_two_receives(), The_gap_still_in_progress_does_not_count_towards_the_longest(), Perpetuum.Tests.Unit (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, FindSpawnPosition(), HandleMessage(), GetNextWave(), GetHomePos(), foreach(), CheckMessage(), catch() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, AppendPlayerTopScoresToPacket(), while(), PlayerItemProgress, SubmitItem(), UpdateOrDeleteItem(), UpdateProgess(), IsInRangeOf3D() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, CanSave(), BuildSummary(), Cancel(), LoadCloneAsync(), nameof(), OnCloneSourceChanged(), InitializeAsync() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsUniqueCategoryFlags(), return(), IsCategory(), IsCategoryExists(), Perpetuum, GetCategoryFlagsTree() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, OnFilterTextChanged(), DeletePackage(), NewPackage(), LoadSelectedDetailAsync(), LoadAsync(), PackagesViewModel(), SaveNewPackage() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, GetCharacterWizardInfo(), foreach(), if(), HardcodedLookUp(), DoTeleport() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, return(), OpenMail(), NewMassMailCount(), Perpetuum.Services.Mail, ListFolder(), if() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, MissionInProgressCollector, AnyMissionOfCategotryRunning(), IsMissionCurrentlyRunning(), AnyMissionOfCategotryAndLevelRunning(), GetMissionsInProgress(), AddMissionInProgress() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, foreach(), CompressNodeValues(), Delete(), DecompressNodeValues(), using(), MineralNodeRepository() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess(), CollectMissionSpots(), ArgumentOutOfRangeException(), Start(), foreach(), Perpetuum.Services.MissionEngine (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, UpdateProperty(), OnAction(), GeoScannerModule(), ConsumeAmmo(), MiningProbeAccuracy(), if() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): Position.cs, Equals(), DirectionTo(), IsWithinRangeOf2D(), GetRandomPositionInRange2D(), IsInRangeOf2D(), GetUlongHashCode(), if() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, CreatePacket(), IsConnected(), OnProcessOutputPacketData(), OnDisconnected(), Dispose(), fixed(), Perpetuum.Network (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, using(), IsValidPosition(), UpdateCorporation(), ToWorldPosition(), Perpetuum.Zones, FindWalkableArea(), CheckLinearPath() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, Initialize(), DeleteDecor(), foreach(), DeleteDecorSql(), DrawDecorEnvironment(), SpreadDecorDelete(), Perpetuum.Zones.Decors (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, while(), LoadVelocityAsync(), var(), return(), Perpetuum.AdminTool.Economy, EconomyMarketHealthRepository() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, catch(), ActiveLayer(), while(), Update(), lock(), if() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, switch(), RemoveAllOverheatEffects(), AddOverheatEffect(), OverheatHandler(), Increase(), if() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, SignIn(), SendMessage(), SignOut(), Start(), SelectCharacter(), FakeSession() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): Area.cs, for(), Equals(), Contains(), Distance(), Clamp(), Area(), Union() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadConfigAsync(), foreach(), LoadPricingTraceAsync(), LoadOrdersAsync(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), LoadNicFlowAsync() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, catch(), SwitchZoneDegrade(), using(), ZoneSetTilesControl(), SendMessageToAll(), if(), foreach() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnCompleted(), foreach(), if(), Observable, Create(), Unsubscribe() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllianceInfo(), AllianceNameOrNickTaken(), GetAllianceEidByFractionString(), foreach(), AllianceRoleHistory(), switch() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, IsHostilePlayer(), AddThreat(), IsDetected(), IsHostileFor(), HasCommandBotPrimaryLock(), UpdateVisibility(), Perpetuum.Zones.RemoteControl (+5 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), using(), DeleteMail(), DeleteFolder(), MoveToFolder(), Perpetuum.Services.Mail, OpenMail() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, DirectionTo(), Distance(), while(), IsInRange(), GetNonDiagonalNeighbours(), GetNearestPoint(), OffsetInDirection() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Corporation, Create(), values(), Perpetuum.Groups.Corporations, GetLandMineEids(), GetMaximumProbeAmount() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, CollectMyMissions(), ToDictionary(), ToString(), Perpetuum.Services.MissionEngine.Missions, GetConfigMissionsByCategoryAndLevel(), MissionAgent() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), TwoPointIslandValidator(), CreateValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LoadAllValidators(), IsTargetSelectionValid() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Deserialize(), ServerInfoManager(), SaveServerInfoToDb(), Perpetuum.Services.Relay, IServerInfoManager, PostCurrentServerInfoToWebService() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, ResetLogoutTimer(), SendBeamIfVisible(), SendBeam(), IZoneSession, Perpetuum.Zones, Stop() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckActiveModules(), if(), CheckContainerType(), CheckFieldTerminalRange(), HandleRequest(), CheckPvpState() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), Perpetuum.AdminTool.EquipmentSets, BuildRenameSet(), BuildInsertSet(), BuildInsertMember(), BuildUpsertThreshold() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByName(), GetDefinitionsByCategoryFlag(), GetAll(), GetByCategoryFlags(), GetByEid(), TryGet() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, Perpetuum.Zones.PBS.Connections, return(), GetDisplayType(), ToDictionary(), InsertToDb(), Equals(), DeleteFromDb() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyFalloff(), ModifyOptimalRange(), GetParentRobot(), ModifyCycleTime(), if(), Ammo (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, catch(), AcceptVisitor(), CanUseAndCheckError(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), IsInAlarmSwitchRange(), CreateSuccessBeam() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), AcceptVisitor(), AddItem(), if(), OnLoadFromDb(), Perpetuum.Groups.Corporations (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, ReloadRegistration(), if(), IsAllProbesVisible(), OnUnitsFound(), OnDeviceDead(), GetProbeInfo(), GetMaxRegisteredCount() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetTeleportColumns(), GetStaticUnits(), GetBuildingsDictionaryForCharacter(), UpdateUnitRelations(), Perpetuum.Zones, IsUnitWithCategoryInRange(), GetUnits() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitSingleTileTerraformingOperation(), VisitTerraformingOperation(), FeedbackTypeSelector, Factory(), VisitLevelTerraformingOperation(), using(), Update() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, DirectClear(), Clear(), while(), Update(), OnStateChanged(), Perpetuum.StateMachines (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), PresencesView(), OnShowFlocksClick(), OnRemoveClick(), OnReloadClick(), OnSaveClick() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendDrawFunctionFinished(), MissionTargetSuccessLogEntry, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord(), SendBitmapFinished(), DrawMissionTargetLog(), ArgumentOutOfRangeException() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, foreach(), CheckTimer(), FindSpawnPosition(), IsLocalRadiusClearForBase(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, return(), ToString(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralConfigurationReader, IMineralConfiguration, MineralConfigurationReader (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, DockingBaseMapVisibility(), AddToDictionary(), Perpetuum.Zones.PBS, OnSave(), PBSTerritorialVisibilityHelper(), NetworkMapVisibility() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdateVisibility(), Perpetuum.Units, IsInRangeOf3D(), IsDetected(), IsVisible(), GetVisibleUnits() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Factory(), EnqueuePlayer(), catch(), ProcessQueueAsync(), foreach(), GetQueueInfoDictionary(), ProcessQueue() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToDictionary(), ToString(), CheckStanding(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate, MissionStandingChange() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, IsHostileFor(), AcceptVisitor(), IsFriendly(), OnUpdate(), OnAggression(), Kill(), OnUnitLockStateChanged() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToString(), CreateFlock(), ClearFlocks(), AddDebugInfoToDictionary(), ToDictionary(), OnFlockNpcCreated() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTop10Async(), LoadTotalNicAsync(), LoadTop10CorpAsync(), LoadSnapshotsAsync(), LoadIdleNicAsync(), while() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetRenewRequired(), OnApplyingEffect(), CanApplyEffect(), Perpetuum.Modules.EffectModules, RemoveEffect(), if() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, EnqueueCompletionSource(), Connect(), ClientConnection(), SendHandshake(), OnReceived(), Send() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, IN(), GetPosition(), Perpetuum.Services.RiftSystem, ICustomRiftConfigReader, IsExcluded(), TrySpawnRift(), GetExclusionCategories() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, foreach(), catch(), ReleaseAllUpnp(), InitRelayManager(), InitGame(), Map(), InitContainer() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, ToDictionary(), PublicCorporationHangarStorage(), Perpetuum.Containers, GetCorporationHangarRentInfo(), GetParentDockingBase(), if() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, CompareTo(), CalculateCost(), while(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), FindNextRoamingPosition() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Grid(), GetCellCoordIndex(), GetCell(), GetCells(), foreach(), while() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToDictionary(), Perpetuum.Items, ItemProperty(), ToDebugString(), IsRelated(), UpdateIfRelated(), ToString() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerCycleTime(), CreateDeployableItem(), OnEnterZone(), Initialize(), IsMedicineLeft(), Kill(), HealWallsInRadius() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, JoinMember(), GetGangByMember(), GetGang(), IGangManager, DisbandGang(), SetRole() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, IBeamBuilder, Beam(), Build(), WithSlot(), WithState(), WithSource(), WithBulletTime() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, foreach(), Delete(), ToDictionary(), switch(), ProductionInProgressRepository(), PauseProduction(), GetAllByFacility() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, ToString(), SapAttackers(), NotImplementedException(), HasActivePresence(), if(), GetNextPresence() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Start(), Perpetuum.Services.Insurance, Refresh(), RefreshAsync(), InsurancePriceRefreshService, using() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnSummonSuccess(), Initialize(), OnDead(), OnRemovedFromZone(), OnEnterZone(), CheckDefinitionRelatedConditionsOrThrow(), catch() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, Visit(), InfoBuilder(), catch(), if(), GetEntityDefaults() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, IsDBNull(), RecordToDictionary(), Perpetuum.Data, GetValue(), RecordsToDictionary(), Contains(), GetStepper() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, TakeSnapshot(), Start(), Perpetuum.Services.Economy, Stop(), Init(), Update() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetAdditiveComponent(), Refine(), GetMaterialMultiplier(), GetMaterialExtensionBonus(), RealMaxSlotsPerCharacter(), Perpetuum.Services.ProductionEngine.Facilities (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, using(), if(), HandleRequest(), Perpetuum.RequestHandlers (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, CreateActiveEnergyState(), AcceptVisitor(), OnUpdate(), IsContributing(), OnEnterZone(), GetDebugInfo(), GetLevelIncrease() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, using(), if(), HandleRequest(), ChangeAmmo(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToOnlineCharacters(), SendToCharacter(), SendToAccount(), SendByCorporationRole(), Perpetuum (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, AppendToPacket(), SetFlag(), if(), Perpetuum.Units, OnArmorChanged(), return() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): Damage.cs, Damage(), Build(), CalculatePlantDamages(), CalculateDamages(), foreach(), DamageBuilder, IDamageBuilder (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, Perpetuum.Items.Templates, FilterByMissionLevel(), GetStarterMaster(), GetRandomDummyDecoyOthers(), GetRelatedTemplateOrDefault(), GetRelatedTemplate() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionByName(), GetExtensionByID(), Extension(), GetRequiredExtensions(), GetExtensionName(), GetExtensionIDsByName(), GetExtensionPrerequireTree() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), Remove(), GetMostValuableTarget(), Contains(), if(), IndustrialValueManager (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendPacket(), ResetLogoutTimer(), SendBeamIfVisible(), SendBeam(), Perpetuum.Zones, EnqueueLayerUpdates() (+4 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), ToDictionary(), FromDbDataRecord(), return(), Perpetuum, GetHashCode() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, TryPriorityStrategy(), UpdateHostiles(), SetPrimaryUpdateDelay(), UpdatePrimaryTarget(), while(), ProcessHostiles(), BuildPath() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, Perpetuum.Threading.Process, AsTimed(), AsyncProcess(), if(), CompositeProcess(), ToAsync() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, GetIssuerCorporationByCategory(), DeleteFromDb(), FromRecord(), ContainerLocator, Perpetuum.Services.MissionEngine.MissionStructures, Insert(), Init() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), converter(), ConvertEnumerableStringObject(), if(), ConvertLong(), ConvertInt(), foreach() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Perpetuum.Zones.PlantTools, CountNonDiagonalPlants(), foreach(), GetTargetPlantType(), Deploy(), catch(), PerpetuumException() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ThreatManager, GetOrAddHostile(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Contains() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, CompareTo(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), FindNextRoamingPosition(), GetHashCode(), foreach(), while() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnRemoveClick(), OnSaveClick(), if(), InitializeComponent() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, FindNextRoamingPosition(), RunTask(), IsAllNotIdle(), if(), RoamingState(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, IStandingRepository, InsertOrUpdate(), GetStandingForCharacter(), GetAll(), GetStandingLogs() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, foreach(), BuildInsertPackageItem(), BuildInsertPackageWithItems(), BuildUpdatePackage(), BuildInsertPackage(), RawSqlChange() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, return(), Update(), Delete(), AccountRepository, Perpetuum.Accounting, GetAll(), GetBySteamId() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, DrawWorstSpotsMap(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), switch(), GetColorBySpotType(), foreach() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, TestSignInHandler(), An_ordinary_login_reports_no_ghost_at_all(), LoadAccount(), private(), Perpetuum.Tests.Unit, return() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): Module.cs, GetPropertyModifier(), BuildModuleInfoPacket(), AcceptVisitor(), Perpetuum.Modules, ToDictionary(), Unequip(), SimulateRobotPropertyModifiers() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, ToDictionary(), Perpetuum.Zones.Teleporting, if(), GetTeleportDescriptions(), OnEnterZone(), OnRemovedFromZone() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, SplittableLootGenerator(), GetInfos(), if(), LootGenerator(), Perpetuum.Services.Looting, GetGenerators() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, if(), ModifyValueByOptimalRange(), SendModuleStateToPlayer(), IsInRange(), SendModuleErrorToPlayer(), GetLineOfSight(), AddProperty() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, Factory(), BoundingArea(), Update(), Perpetuum.Zones.PBS, SubmitMore(), Start(), HighwaySegmentInfo (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, SetupEffect(), OnAction(), AddProperty(), NoxModule(), ConsumePlasma() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, CharacterExtensionCollection(), foreach(), SelectById(), if(), GetEnumerator(), Perpetuum.Services.ExtensionService (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, catch(), if(), ConnectionSettingsWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, PwdBox_PasswordChanged() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Perpetuum.Threading.Process, Start(), Stop(), RemoveProcess(), RemoveFirstProcess(), IProcessManager (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), LogEventBase(), Perpetuum.Services.TechTree, Perpetuum.Log, ToDictionary() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, Equals(), CompareTo(), ToString(), TierInfo(), Perpetuum.EntityFramework, if() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RefreshBeam(), RollNextSpawnTime(), OutpostRelicManager(), GetNextRelicType(), for(), MakeRelic() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, CollectEnvironmentData(), Perpetuum.Zones.Environments, FromDictionary(), Position(), ListEnvironmentDescriptions(), Tile, ToDictionary() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), PostCoreSubtract(), TryCollectCoreConsumption(), OnUpdate(), GetChargeAmount(), GetDebugInfo(), OnEnterZone() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsEffect(), Remove(), EffectHandler(), OnEffectChanged(), foreach(), if(), Update() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), Update(), UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty(), CalculateValue() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, MD5(), CreateLayerPath(), CreatePath(), if(), ReadLayerAsByteArray(), WriteLayerAndMD5() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, while(), ServerStart(), PerpetuumServerService2(), StopServer(), StartServer(), if() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, AnonymousProcess(), foreach(), AddProcess(), CompositeProcess(), Start(), Update() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsQualifyingTarget(), IsInRangeOf3D(), if(), HunterDrone(), IsDetected(), UpdateVisibility() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IsMember(), GetAllByCharacter(), HasMembers(), Insert(), IChannelMemberRepository, Perpetuum.Services.Channels (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PerpetuumException(), HarvestPlant(), GetHarvestedAmountPerCycle(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, Factory() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), if(), OnRemove(), ExtendTimerOnce(), BroadcastSAPInfoPacket(), foreach(), SendSAPPlayerInfoPacketToPlayer() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, Perpetuum.Zones.Intrusion, DoSiegeCorporationSharePayOutAsync(), IntrusionHelper, GetMySitesLog(), foreach(), using() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, WriteLog(), ToRetreatIndustrialDroneAI(), ToAggressorAI(), Update(), UpdateIndustrialTarget(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), Perpetuum.Services.Channels, Log(), MemberLeft(), MemberJoin(), ChannelLogger() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnDeleteEntityClick(), OnDiscardClick(), OnPickCategoryClick(), OnSaveClick(), OnAddStatClick(), FindParentEntitiesVm() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), Update(), Insert(), UpdateLeader(), Perpetuum.Groups.Gangs, GetAll(), Delete() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, OnRemoveFromGame(), GetStorage(), GetPricePerSecond(), InitConnected(), if(), foreach(), CheckFacilitySlots() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, Initialize(), RemoveComponent(), LoadFromClone(), UpdateCategory(), AddComponent() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), BeginSummonState(), Enter(), AddSummoner(), WaitForSummonersState(), Summoner(), OnSummonSuccess() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, foreach(), CalculateHashCode(), Update(), Insert(), Perpetuum.Data, ToDictionary() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, Perpetuum.Groups.Corporations, IsAnyRole(), SetRole(), HasAllRoles(), ClearRole(), GetHighestContainerAccess(), GetRelatedRemoveAccess() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): Presence.cs, Log(), CreateAndAddFlock(), if(), foreach(), CreateAndAddFlocks(), OnFlockRemoved(), OnFlockAdded() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfig(), ZoneRiftConfigReader(), ZoneRiftConfigRepository(), Perpetuum.Services.RiftSystem, CreateZoneRiftConfigFromRecord(), GetMaxRifts() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), LogTransaction(), GetMemberRole(), PerpetuumException(), if(), CanPayOut(), AddMember() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, Perpetuum.Services.Relics, GetMax(), GetTimeSpan(), GetZoneConfig(), GetZoneRelicConfiguration(), RelicZoneConfigRepository() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, CombatLogger(), catch(), Factory(), if(), Log(), Perpetuum.Zones.CombatLogs (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), Perpetuum.Zones.Beams, Subscribe(), if(), OnSubscribe(), foreach() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, for(), DocumentedNames(), Every_documented_function_exists(), Every_documented_stored_procedure_exists(), ProcedureNameFromDocumentedFileName(), RoutineNames() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, foreach(), BuildStatChanges(), BuildInsertEntityWithStats(), ComputeDeleteChanges(), ComputeChanges(), Perpetuum.AdminTool.Editing (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), WriteLog(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), FillModuleActivators(), ToAggressorAI(), ShouldStopFleeing() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, foreach(), if(), ProgressCounter(), OnHandleMissionEvent(), HandleMissionEvent(), ToString(), ZoneMissionTarget() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, Perpetuum.AdminTool.Economy, LoadRawmatLast30Async(), LoadNicOutLast30Async(), LoadInsuranceCoverageAsync(), LoadAsync(), if() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyCollection, if(), GetUpdatedProperties(), OnPropertyChanged(), OptionalPropertyChangeEventHandler(), GetEnumerator() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), GetStandingsList(), IStandingHandler, ReloadStandingForCharacter(), Perpetuum.Services.Standing, GetReputationFor() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ComputeDistrict(), Area(), ToArea(), IsNeighbouring(), GetHashCode(), GetNeighbours(), Perpetuum.Collections.Spatial (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), ResetToDefaultValue(), ToString(), Perpetuum.Items, Multiply(), AppendToPacket(), Add() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ToDictionary(), RobotTemplateFactory(), Perpetuum.Items.Templates, OnBuild(), CreateFromDictionary(), ItemScoreSum(), ModulesFromDictionary() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetWithinOptimal(), TargetRandom(), TryInvokeStrategy(), CombatTargetSelectionStrategy(), TargetMostHatedOrClosest(), Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, lock(), foreach(), if(), Install(), RowsAffectedFor(), When() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), OnTargetScanned(), ScanItems(), Perpetuum.Zones.Scanning.Modules, if(), ContainerScannerModule (+3 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, foreach(), catch(), OnBeforeRemovedFromZone(), SetTurretType(), using(), Perpetuum.Zones.RemoteControl, OnUpdate() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems(), HandleRequest(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, catch(), Flush(), while(), Perpetuum.Log.Loggers, if(), foreach() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), LoadFromClone(), Perpetuum.AdminTool.NewItem, Initialize(), AddConfigRow(), HasDuplicateConfigColumns() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), Perpetuum.Services.TechTree, GetHashCode(), ToString(), Traverse(), ToDictionary(), Extension() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFeeExtensionBonus(), GetFacilityInfo(), catch(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), InsuranceQuery(), GetTimeExtensionBonus() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, SetOnlineStatus(), ToDictionary(), GetDebugInfo(), OnInsertToDb(), OnLoadFromDb(), ExtractWithinRange(), OnUpdateToDb() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, DeleteFromDb(), WriteLog(), if(), PaybackCollateral(), PaybackHalfCollateral(), PaybackReward(), TransportAssignment() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, RefreshOriginalFromCurrent(), OnPropertyChanged(), Perpetuum.AdminTool.Entities, OnIsQueuedChanged(), CreateNew(), ApplySnapshot() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, if(), foreach(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch(), GenerateFakeInfoByChoosenPosition(), GenerateFakeInfoForArtifact(), MissionTargetSuccessInfoGenerator() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetProductionDuration(), GetItemReserchLevelByCalibrationProgram(), GetOriginalDefinitionFromPrototype(), IsItemResearchable(), IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine, GetResultingDefinitionFromCalibrationDefinition() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), Write(), Dispose(), ReadLock(), if(), TimeoutException() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, ConsumeAmmo(), ClearChildren(), AddChild(), CheckLoadableAmmo(), InitAmmo(), GetAmmo(), Perpetuum.Modules (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, RemoveModPropertyRow(), RemoveAggModRow(), Initialize(), AddModPropertyRow(), foreach(), AddAggModRow() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, Sender(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, GetFittingPresetRepository(), if(), SendAllPresetsToCharacter() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect(), switch(), ShieldGeneratorModule(), AddProperty() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, Perpetuum.Groups.Corporations, AddVolunteer(), GetExpiredVolunteers(), IVolunteerCEOService, GetVolunteer(), ClearVolunteer() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, MissionBonusCollector, RemoveBonus(), GetBonusWithConditions(), Perpetuum.Services.MissionEngine.MissionBonusObjects, ToDictionary(), foreach() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, CreateUpdateProfiler(), action(), return(), Perpetuum, if(), Profiler (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnShowAllCategoriesClick(), OnNewEntityClick(), OnReloadClick(), OnCategoryTreeSelectedItemChanged(), InitializeComponent() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), GetAll(), Insert(), Get(), IRepository, Perpetuum (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), for(), Perpetuum, Rc4(), lock(), Decrypt() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, PerpetuumException(), OnBalanceUpdating(), GetBalance(), OnCommited(), Perpetuum.Accounting, if() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnLogoutClick(), InitializeComponent(), OnCommitClick(), catch(), MainWindow(), Close() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), IsCategoryMatch(), ObjectiveFilterOption(), if(), foreach(), catch(), ScoringModeOption() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Dispose(), CreateCommand(), Perpetuum.Tests.Fakes.Data, Open(), FakeDbConnection(), ChangeDatabase() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, DoGetRelicListDictionary(), foreach(), if(), UpdateRelics(), SpawnRelic(), RefreshBeam(), while() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, ProcessQueue(), foreach(), Create(), EnqueueMove(), Perpetuum.Players, IsUpdateValid(), StopAndDispose() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, IsSet(), Perpetuum.AdminTool.Entities, Set(), foreach(), AttributeFlagsCatalog(), Describe() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, CanApplyEffect(), AddProperty(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), SetupEffect(), RemoteSensorBoosterModule() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, ZonesModule, WeatherService(), WeatherEventListener(), if(), StrongholdPlayerStateManager(), foreach() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, ZoneTicket(), using(), TryDecrypt(), CreateAndEncryptFor(), Perpetuum.Zones, if() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, CheckPowerGridForModule(), UpdateRelatedProperties(), InitProperties(), Perpetuum.Robots, GetPropertyModifier(), CamouflageBonus(), BuildPropertiesDictionary() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, RemoveUnit(), Perpetuum.Zones, SetGang(), GetPlayer(), AddUnit() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, CheckNonConcreteAndThrow(), if(), for(), IsWallAmountMatch(), IsWallConditionsMatch(), PlantSeedDeployer(), PlaceConcreteOrThrow() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), Ice(), if(), SparkActivator(), PerpetuumException() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Update(), UserZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, foreach(), Insert(), GetAll() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonActivityRate, SeasonObjective, SeasonCharacterPoints, SeasonLeaderboardReward, SeasonPackageItem (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, Update(), Perpetuum.Tests.Fakes.Sessions, EnqueueAccount(), Start(), FakeRequest(), Stop() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Log(), AttachListener(), foreach(), Update(), while(), Stop(), Start() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, ExtensionPickItem(), HasDuplicates(), foreach(), LoadFromClone(), Initialize() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): Flock.cs, LootGenerator(), RemoveMember(), OnAllMembersDead(), OnNpcCreated(), if(), AddMember(), Flock() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), foreach(), for(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickCategoryMain_Click(), NewItemDialog(), OnPreviewKeyDown(), Perpetuum.AdminTool.Views, PickCalibrationCategory_Click(), PickAttributeMain_Click(), Close() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), foreach(), if(), OnCompletedTransaction(), OnSaveToDb(), OnRollbackTransaction(), Entity() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Get(), DeleteByID(), GetAll() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetCommon(), GetAllByDockingBase(), GetAllByCharacter(), GetAll(), Get(), Delete(), Perpetuum.Services.Sparks.Teleports (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Perpetuum.Zones.Beams, NewBuilder(), if(), Dispose(), Start(), BeamBuilder() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, IsPublic(), GetDefaultValue(), AggregateFieldExtensions(), if(), GetFormula(), return() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Timeout(), SetParameters(), using(), Perpetuum.Data, CommandText(), DbConnectionFactory(), ExecuteSingleRow() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, action(), using(), Perpetuum.Data, CreateTransactionAsync(), TransactionScope(), DbQueryFactory() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendNodeUpdate(), OnConstructionLevelChanged(), OnOnlineStatusChanged(), SendAttackAlert(), ForceDeconstruct(), OnOrphanedStateChanged(), if() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, ZoneSectorList(), ToDictionary() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, FindSpawnPosition(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), GetActiveReinforcments(), GetNextWave(), OnSpawning(), CheckState() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), if(), GetNodes(), GetItems(), Perpetuum.Collections.Spatial, QuadTreeNode() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests.cs, Duration_above_fourteen_days_is_rejected(), Bonus_above_twenty_five_is_rejected(), Activation_adds_duration_to_remaining_time(), for(), Perpetuum.Tests.Unit, ServerWideEpBonusStateTests (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, foreach(), RemoveFlock(), OnFlockAllMembersDead(), OnFlockAdded(), OnUpdate(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, EquipmentSetsView(), InitializeComponent(), OnAddMemberClick(), if(), OnAddThresholdClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToIntArray(), ToInt(), ToLong(), while(), Perpetuum.AdminTool.Templates, LoadAllAsync() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), Enter(), EnergyStateFactory(), IsHostile(), ActiveCoreState(), if(), PBSTurret() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), catch(), if(), lock(), HandleRequest() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddKey(), UnusedLanguages(), TryAddLanguage(), while(), Perpetuum.AdminTool.Translations, Load(), InvalidOperationException() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, if(), GetWallet(), CharacterWalletHelper(), AddToWallet(), walletFactory(), TransferCredit() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): Layer.cs, SetArea(), fixed(), if(), GetArea(), Perpetuum.Zones.Terrains, GetValue(), SetValue() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, HandleRequest(), using(), SetItemName(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnEnterZone(), OnUpdate(), SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, IsDeconstructAllowed(), AuthorizedCorpOfficers(), foreach() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, RobotHelper(), LoadRobotOrThrow(), Perpetuum.Robots, IsSelected(), GetOrLoadRobotForCharacter(), GetRobot() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, GetStorage(), foreach(), GetAll(), ToDictionary(), ToString(), ZoneConfigurationReader() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, if(), catch(), foreach(), CleanUp(), Perpetuum.Services.MarketEngine, Update() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, SetCurrentTargetOrder(), foreach(), GetRunningMissionsSql(), Init(), LoadZoneTargets(), Perpetuum.Services.MissionEngine.Missions, CreateFromProgressUpdate() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), GetRandomModifier(), Perpetuum.Zones.Scanning.Scanners, foreach(), CalculateTime(), if() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), Perpetuum.Zones.Effects, SetCorporationEid(), OnTick(), CorporationEffect, OnRemoved() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendByteArray(), AppendByte(), ReadBytes(), BinaryStream(), AppendLong(), AppendInt(), if() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, while(), OnHandleSocketException(), OnProcessReceivedRawData(), OnReceived(), TcpConnection(), Receive(), if() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, SqrDistance(), ToPosition(), Vector2(), Point(), for(), if(), GetNeighbours() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, Perpetuum.AdminTool.Templates, RefreshOriginalFromCurrent(), CreateNew(), OnIsQueuedChanged(), ApplySnapshot(), OnPropertyChanged() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), CreateFromRecord(), LoadByProductionId(), if(), IsActive(), GetDecalibratedEfficiencies(), SetRounds() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), AddToFinishedMissions(), GetFinishedPeriodicMissions(), GetFinishedAndLastMissions(), FinishedMissionsClearCache(), GetSuccessfullyFinishedMissions() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), IsHostileFor(), Perpetuum.Zones.Eggs, foreach(), AcceptVisitor(), AreaBomb (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), GetArtifacts(), GetArtifactInfo(), DeleteArtifact() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetSpreadingBasedWinnerPlantType(), for(), GetPlantRule(), GetPlantInfoForClient(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, OnUpdate(), OnBeforeRemovedFromZone(), IsHostilePlayer(), RemoveFromZone(), SetCommandRobot(), SetBandwidthUsage(), Scoop() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, Perpetuum.Modules, GetDamageBuilder(), OnError(), OnAction(), ModifyValueByReactorRadiation(), foreach(), AcceptVisitor() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Insert(), CreateTeleportDescriptionFromRecord(), in(), if(), GetAll(), UpdateActive() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), DequeueTerraformingOperations(), AffectedTile(), while(), foreach(), SendAffectedPositions(), TerraformHandler() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest, HandleRequest(), CreateMessageToClient(), if(), Perpetuum.RequestHandlers.Socials, PerpetuumException() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): Item.cs, CheckOwnerOnlyCharacterAndThrowIfFailed(), if(), foreach(), AddPropertiesToDictionary(), GetBasePropertyModifier(), CanStackTo(), Unstack() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentForDecor(), Perpetuum.Zones, DrawEnvironmentByUnit(), ZoneExtensions, DrawEnvironmentByDefinitionAndPosition(), CleanEnvironmentByUnit(), BlockingInfo() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, RelayInfoBuilder(), ToDictionary(), if(), Factory(), Build() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, foreach(), BackgroundProcess(), catch(), MarketModifyOrder(), Perpetuum.RequestHandlers.Markets, using() (+2 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnEnterZone(), foreach(), CheckDeploymentAndThrow(), GetTargetUnits(), ApplyEffect(), OnUpdate(), SetDespawnTime() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), NpcChatEcho(), ChatEcho(), if(), HandleMessage(), DirectMessenger() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), EffectTargetSelector(), AuraEffect, OnTick(), ToString(), OnRemoved(), Perpetuum.Zones.Effects (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, Perpetuum.Containers, PublicContainer, return(), AcceptVisitor(), CreateWithRandomEID(), if() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), ClearPlantsCircle(), Perpetuum.Zones.Terrains, foreach(), CreateGarden(), ClearConcreteCircle(), action() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, PBSRegGetEidsByRegisteredCharacter(), ClearMembersFromSql(), foreach(), DeleteRegisteredMembers(), GetRegisteredMembers(), WriteRegistersToDb() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), if(), CreateFrom(), ModuleInfo(), Perpetuum.Robots.Fitting, FittingPreset() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, IRelicLoot, Perpetuum.Services.Relics, RelicLootReader, HasValidLoots(), GetRelicLoots(), foreach(), CreateRelicLootFromRecord() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, if(), AddNode(), foreach(), GenerateNewNode(), GetNodesByArea(), WriteLog(), TryGetNode() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, SetActivePresence(), ToString(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), DeactivatePresence() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, if(), Perpetuum.Zones.PBS.CoreTransmitters, PBSCoreTransmitter(), PBSActiveObjectAction(), GetDebugInfo(), AcceptVisitor() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, if(), foreach(), HandleRequest(), catch(), Perpetuum.RequestHandlers.Zone, using() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), GetSlimInfo(), GenerateMissionFromRecord(), InitIssuer(), if(), LoadIssuer(), ArgumentOutOfRangeException() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI(), Update(), if(), ToHunterRetreatAI(), Enter() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetResearchLevelByDefinition(), GetCalibrationDefaults(), GetResearchLevel(), ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateMemberRole(), Perpetuum.Groups.Gangs, GetGangIDByMember(), DeleteMember(), InsertMember(), IGangRepository (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.Missions, foreach(), CheckConsistency(), LoadIssuer(), CoinQuantity(), IsExistingIndex() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, PBSHighwayNode(), WarmUpEnergyState(), RefreshAll(), if(), EnergyStateFactory(), ActiveEnergyState(), foreach() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, CreateItem(), HandleRequest(), CreateItemRequestHandler(), if(), Perpetuum.RequestHandlers, GetTargetContainer() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, MarketAutoOrdersManager, ConsolidateStatistics(), ConsolidateStatisticsAsync(), Stop(), Start(), RecalculatePricesAndRenewOrdersAsync(), Update() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), Perpetuum.Zones.Intrusion, IntrusionSiteInfo(), SetOwner(), if(), SaveToDb() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Update(), Start(), Stop() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Set(), EntityDynamicProperties, Contains(), Remove(), Perpetuum.EntityFramework, return(), Clear() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetTransactionType(), SetCharacter(), SetCreditBalance(), SetInvolvedCharacter(), Perpetuum.Common.Loggers.Transaction, SetCreditChange(), TransactionLogEventBuilder (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), if(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), IdleAI(), ToAggressorAI() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, PowerGridProperty(), SimulateFitting(), if(), DecayChanceProperty(), AddProperty(), CalculateValue(), CpuProperty() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), NpcDeathLogEvent, Write(), PlayerDeathLogger(), Perpetuum.Players, if() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthOutcome, Authenticator(), AuthenticateAsync(), Perpetuum.AdminTool.Data, ToSha1(), catch() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), ToString(), Perpetuum, Create(), if(), foreach() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, GetAll(), Get(), CachedCharacterProfileRepository(), Perpetuum.Accounting.Characters, NotImplementedException(), Remove() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToScanResult(), ToDictionary(), MineralScanResultItem(), Create(), if(), return() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, Perpetuum.Zones.PBS, if(), IStandingController, PBSStandingController(), IHaveStandingLimit, AddStandingInfoToDictonary() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketConfigViewModel(), LoadAsync(), foreach(), if(), catch() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, HandleRequest(), foreach(), CalculateBufferOffset(), Perpetuum.RequestHandlers.Zone, ZoneSmooth, return() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), FormatConfigValue(), RawSqlChange(), Perpetuum.AdminTool.NewItem, if(), foreach() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Stop(), foreach(), Start(), RefreshQueue(), Perpetuum.Services.Relay, EnqueueAccount(), catch() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, MarketAddCategory(), if(), HandleRequest(), foreach(), using(), switch() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), DynamicArtifactInfo(), ArtifactInfo(), NonPersistentArtifactInfo(), ToString(), Perpetuum.Zones.Artifacts (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), foreach(), BuildScanOneTileResultPacket(), OnMineralScanned(), if(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, DistanceFromLineSegment(), ReverseTensionedEaseInEaseOut(), Vector2(), TensionedEaseInEaseOut(), Perpetuum, DistanceFalloff(), DirectionTo() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), BuildInsert(), BuildDelete(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, RawSqlChange() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), CreateReportData(), if(), CombatLogSaver(), Perpetuum.Zones.CombatLogs, foreach() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneArmorMax(), ModifyDroneHarvestingAmount(), ModifyDroneMiningAmount(), ModifyDroneDamage(), Initialize(), AcceptVisitor(), Perpetuum.Items.Ammos (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, ItemShopEntry(), EntriesToDictionary(), foreach(), GetEntry(), CreateItemShopEntryFromRecord(), IsInOperationRange(), Perpetuum.Services.ItemShop (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsRandomMissionAvailable(), IsCollectorAvailable(), IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel(), IsMissionRunningWithThisCategoryAndLevel(), IsConfigMissionAvailable(), Perpetuum.Services.MissionEngine (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSResearchLabEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRepairEnablerNode (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), foreach(), Perpetuum.Zones.Scanning.Scanners, BuildPacket(), RandomizeDirection(), OnMineralScanned() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, if(), Invariant(), The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Perpetuum.Tests.Integration.Content, foreach(), Every_documented_content_invariant_holds(), ContentInvariantTests (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), OnPropertyChanging(), CalculateValue(), if(), OnPropertyChanged(), OnAfterPropertyChanging(), NullProperty() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, BuildInsert(), BuildDelete(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, if(), RawSqlChange() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, using(), if(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer(), foreach(), TransportAssignment(), catch() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetRobotComponentExtensionBonus(), GetAllCorporationExtensions(), GetAllMajorExtensions(), GetAllSparkExtensions(), GetAllSchoolExtensions(), foreach(), GetExtensions() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, switch(), CalculateValue(), GetDamageBuilder(), CheckAccuracy(), Perpetuum.Modules.Weapons, ApplyEffectModifiers(), UpdateProperty() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, foreach(), catch(), Perpetuum.RequestHandlers.Zone.PBS, if(), using(), PBSMakeConnection (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, ContainerFinder(), HandleRequest(), ContainerMover, foreach() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, if(), CategoryFlagsPickerWindow(), OnCancelClick(), OnDoubleClick(), Perpetuum.AdminTool.Views, OnOkClick() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, SupportAI(), foreach(), EnsureLock(), RunSupportModules(), BuildPath(), if(), while() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), Cancel(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, LockEventHandler(), Lock(), switch() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, BuildDelete(), BuildInsert(), ComputeBulkChanges(), if(), foreach() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, Perpetuum.Zones.NpcSystem.SapAttackers, DeactivatePresence(), IsActivePresence(), SapAttackerPresence(), ToString(), SetActivePresence() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), ReprocessSession(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine, GetQueryDictionary(), Factory() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), for(), foreach(), GoodiePackHandler(), Redeem(), if(), CreateFromRecord() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, GetTargetUnits(), CheckDeploymentAndThrow(), foreach(), ApplyEffect(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnUpdate() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmap(), SaveBitmapHelper(), Bitmap(), CreateBitmap(), if(), CreatePassableBitmap() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, AcceptVisitor(), RemoteArmorRepairModule(), if(), OnError(), OnRepair(), Perpetuum.Modules (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), AcceptVisitor(), CreateSuccessBeam(), CanUseAndCheckError(), Use(), SimpleSwitch (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), IsBanned(), Perpetuum.Services.Channels, UnBan(), GetBannedCharacters(), UnBanAll() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic(), MissionStructure(), CreateInteractionBeam(), AcceptVisitor() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, GetAll(), Insert(), ChannelRepository(), Channel(), Delete(), Update() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), RefreshAllAsync(), Perpetuum.AdminTool.Common, RefreshTemplatesAsync(), LookupCache, RefreshEntitiesAsync() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, values(), if(), WriteLog(), Perpetuum.Services.TechTree, GetAll(), CreateLogEventFromRecord() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, GetTrade(), AddTrade(), ClearTrade(), lock(), Perpetuum.Services.Trading, if() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), OnShowPackagesChanged(), if(), foreach(), OnIsInDetailChanged(), BackToList(), SeasonsViewModel() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlock(), GetFlockOrThrow(), GetMembers(), SpawnAllMembers(), Perpetuum.Zones.NpcSystem.Flocks, MembersCount() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, foreach(), BuildPath(), CoveringAI(), UpdateMovement(), PruneInactiveHostiles(), WriteLog(), while() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, Perpetuum.Zones.Effects, GetEffectInfo(), foreach(), GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectDefaultModifiers() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, RequestBack(), InitializeComponent(), Perpetuum.AdminTool.Views, OnReloadClick(), OnLoaded(), if() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, foreach(), BuildInsert(), BuildDelete(), ComputeBulkChanges(), RawSqlChange(), if() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, foreach(), GetApplications(), GetCorporationApplications(), DeleteAll(), GetApplicationsByCharacter() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingHandler(), OnStandingUpdated(), SendStandingDataChangedToHosts(), SetStanding(), GetOrAddStandingHolder(), if(), StandingsHolder() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, IZoneEnterQueueService, GetQueueInfoDictionary(), EnqueuePlayer(), RemovePlayer(), SendReplyCommand(), Perpetuum.Zones (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCorporation(), SetCommand(), ToCharacters(), SetData(), SetupMessageSender(), MessageBuilder() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), Perpetuum.Zones.NpcSystem, UpdatePlayerVisibility(), SelectOptimalLockTargetFor(), switch(), UpdateUnitVisibility() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, switch(), Perpetuum.Bootstrapper.Modules, Load(), TerrainsModule, foreach(), ArgumentOutOfRangeException() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnCommited(), Perpetuum.Accounting.Characters, SetBalance(), OnBalanceUpdating(), switch(), CharacterWallet() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), CreateLoots(), foreach(), if(), SpawnNpcs() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), foreach(), RefreshAsync(), CanRefresh() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, if(), FillBufferWithCurrentAltitude(), AcceptVisitor(), DoTerraform(), VisitTerraformingOperation(), return(), ProcessAreaHelper() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), if(), GetAllianceEidByPostFix(), GetAllDefaultCorporationEid(), GetIndustrialCorpByAlliance(), GetAllianceEidByRace(), LoadAllianceInfo() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), GetEffectiveRateLabel(), OnPropertyChanged(), OnPointsPerUnitChanged(), OnActivityTypeChanged(), if() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Initialize(), HasDuplicateFields(), foreach(), AddRow(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, foreach(), CreateRobotTemplateRelationFromRecord(), Get(), GetAll(), RobotTemplateRelations(), Perpetuum.Items.Templates (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, if(), action(), IsPassed(), Perpetuum.Timers, Reset(), Update() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), Perpetuum.AdminTool.ViewModels, RefreshNow(), CanRefreshNow(), AutoMarketViewModel(), catch() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, catch(), AsyncProcess(), Stop(), while(), Perpetuum.Threading.Process, Update() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), ToDictionary(), ProductionLiveComponent, EffectiveAmount(), IsSkipped(), ProductionComponent() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, using(), PerpetuumException(), SparkTeleportUse(), if() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileWorldTeleport(), using(), VisitMobileStrongholdTeleport(), CreateTeleportStrategy(), GetTeleport(), GetTeleportDescription(), HandleRequest() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromObject(), Perpetuum.GenXY, FromDictionary(), GetHashCode(), IsEmpty(), ToString(), ToDictionary() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), UnBan(), Perpetuum.Services.Channels, IsBanned(), Ban(), IChannelBanRepository (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, GenerateRareMaterials(), RareMaterialInfo(), Perpetuum.Zones.Terrains.Materials, RareMaterialHandler(), if(), CreateFromDbDataRecord() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, RemoveSelectedStat(), Save(), Perpetuum.AdminTool.ViewModels, EnqueueDelete(), Discard(), EntityDetailViewModel(), AddStat() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), OnCompleted(), NotImplementedException(), IEventProcessor, OnError() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker(), if(), Visit(), Perpetuum.Items, CheckExtensions(), Check() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, GetProperties(), OnAction(), if(), Perpetuum.Modules.EffectModules, UpdateAllProperties(), EccmModule() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, HasFlags(), TerrainControlInfo, SetFlags(), return(), Perpetuum.Zones.Terrains, Equals() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Seasons, if(), CreateNew(), SeasonSnapshot, SeasonRow() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): Gate.cs, HasAccess(), if(), UseGateWithCharacter(), using(), OpenOrClose(), for(), DeleteAndCleanUp() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), ToDictionary(), switch(), if() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, Perpetuum.Services.Social, RemoveFriend(), ToDictionary(), ICharacterSocial, SetFriendSocialState(), GetFriends() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): LandMine.cs, GetNoticedUnits(), AcceptVisitor(), OnUnitsFound(), LandMine, UpdateUnitVisibility(), OnUpdate(), Perpetuum.Zones.LandMines (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), NewToken(), Equals(), if(), EffectToken(), GetHashCode() (+1 more)

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, OnDefinitionNameChanged(), BasicPanelViewModel(), OnCategoryFlagsChanged(), LoadFromClone(), SuggestName(), Perpetuum.AdminTool.NewItem, SuggestDescriptionToken()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), InterzonePresenceConfigReader, CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Perpetuum.Threading.Process, AddProcess(), Stop(), UpdateLoop(), while(), Start(), RemoveProcess()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, GrowSpawnState(), for(), NPCBaseSpawnState(), NPCBaseGrowthState(), OnSpawned(), GrowthState(), if()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, RefreshOriginalFromCurrent(), FlockRow(), Perpetuum.AdminTool.Npc, FlockSnapshot, ApplySnapshot(), CreateNew()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, GetTierLabel(), BuildFilteredList(), CategoryFlagsMask(), Perpetuum.AdminTool.Packages, return(), while(), MatchesAnyRoot()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Stop(), Update(), StaleOnlineFlagCensus(), Start(), Perpetuum.Services.Sessions, Report()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, CalculateAbsorbedDamage(), CalculateKersValue(), foreach(), TakeDamage(), while(), Perpetuum.Zones.DamageProcessors, ProcessFirstDamage()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), OnTick(), Perpetuum.Zones.Effects, AppendToStream(), ApplyTo(), EffectEventHandler(), EffectFactory()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, EffectBuilder(), Build(), WithDuration(), if(), WithPropertyModifier(), WithOwner(), foreach()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GangEffect, OnRemoved(), if(), OnTick(), Perpetuum.Zones.Effects, GetTargets()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetAdditiveComponent(), foreach(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), return(), GetMaterialExtensionBonus(), GetFacilityInfo()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), PerpetuumException(), LoadItemAndResearchKit(), return(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), EndResearch()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, SetCurrentWeather(), GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsArtifact(), PayReward(), PayAsMineral(), PayQuantityAndReward(), Log(), if(), MissionTargetRewardCalculator()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), using(), StackItems, CheckFieldTerminalRange()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckFieldTerminalRange()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, FindQuaternionRotationAndMirror(), FindQuaternionRotation(), DecorDescription, GetServerPosition(), ToDictionary(), Perpetuum.Zones.Decors, GetHomogeneousPosition()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Clamp_int_bounds_the_value(), ValueTypeExtensionsTests, ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit, Max_returns_the_higher_of_the_two(), Min_returns_the_lower_of_the_two()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), RandomPassablePositionFinder(), if(), Perpetuum.Zones.Finders.PositionFinders, Find(), FindPositionWithinIsland()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), IChannelRepository, Insert(), Update(), Perpetuum.Services.Channels

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), return(), Perpetuum.Services.EventServices, if(), DiscordPinStateRepository

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, AcceptVisitor(), if(), Perpetuum.Containers.SystemContainers, return(), SystemContainer(), GetByName()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadPlantRulesWithOverrides(), LoadRuleByName(), foreach(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Get(), return(), Trashcan, Perpetuum.Containers.SystemContainers, IsItemTrashed(), MoveToTrash()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Factory(), CorporationLogger(), SetMemberRole(), WriteLogEventToDb(), GetHistory(), Perpetuum.Groups.Corporations.Loggers

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager, Remove(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, AttributeFlagsDescriptionConverter, if(), ConvertBack(), Convert(), Perpetuum.AdminTool.Common, CategoryFlagsDescriptionConverter

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangSetLeader()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CheckErrorAndOmitSwitchActive(), CanUseAndCheckError(), Perpetuum.Services.MissionEngine.MissionStructures, MissionSwitch(), Use(), CreateInteractionBeam(), GetUseResult()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Perpetuum.Services.MissionEngine.MissionTargets, Factory(), if(), DeliveryHelper(), AddKeys(), EnqueueProgressInfo()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, AnonymousProcess(), Create(), Update(), Stop(), Start(), Perpetuum.Threading.Process

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), switch(), SetTargetPosition_ConfigTarget(), if(), CheckTargetConsistency(), PerpetuumException(), Log()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, for(), EnqueuePathFinding(), Start(), Update(), ProcessPathFindingQueue(), Stop(), Perpetuum.Services.PathFind

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, GetFriends(), foreach(), ToDictionary(), RemoveFriend(), SetFriendSocialState(), GetFriendSocialState(), Perpetuum.Services.Social

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, DeleteRelatedExtensions(), Spark, ToDictionary(), Perpetuum.Services.Sparks, SetRelatedExtensions(), foreach()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), if(), while(), GenerateNoise()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, TimeKeeper(), SetStart(), Update(), Start(), Reset(), Perpetuum.Timers

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToPacket(), ToDictionary(), ToString(), ToItem(), MineralScanResult(), Perpetuum.Zones.Scanning.Results

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, MineralScanResultDelete, using(), if(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, using(), if(), HandleRequest(), foreach()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, EntitiesModule, foreach(), NamedParameter(), Perpetuum.Bootstrapper.Modules, Load(), InitItems()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, foreach(), CommandsModule, Perpetuum.Bootstrapper.Modules, typeof(), GetCommands(), Load()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, if(), Close(), InitializeComponent(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views, SeasonWizardWindow()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleport(), if(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), Factory(), DoTeleportAsync()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), OnOkClick(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), if()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, IsBlocking(), GetNextState(), if(), ToDictionary(), PlantPhase, while(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, catch(), CanRefresh(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, var(), TotalIn(), RefreshAsync()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, CalculateSlope(), OnAltitudeAreaUpdated(), if(), SetValue(), return(), Perpetuum.Zones.Terrains, OnAltitudeUpdated()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, if(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), PerpetuumException(), MissionLocation(), Visit()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), Perpetuum.Timers, Update(), _action(), if(), CreateWithRandom()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, CalculateValue(), IsRelated(), UnitProperty(), if(), Perpetuum.Units, foreach()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), IsInRange(), return(), IsZero(), if(), Clamp(), IsApproximatelyEqual()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, HasRole(), ChannelMember(), ToString(), WithRole(), ToDictionary(), Perpetuum.Services.Channels

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Perpetuum.Zones.Locking.Locks, ToString(), UnitLock(), if(), AcceptVisitor(), Equals()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, HasArtifacts(), GetNextArtifactType(), Perpetuum.Zones.Artifacts.Generators, while(), GenerateArtifacts(), FindArtifactPosition(), foreach()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), VisitLock(), ILockVisitor, Perpetuum.Zones.Locking, LockVisitor

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, if(), Update(), Start(), SelectRandomDirection(), RandomMovement(), Perpetuum.Zones.Movements

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), catch(), using(), GetVolunteer(), TakeOverCeoRole(), Perpetuum.Groups.Corporations

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), ToActiveAI(), SelectPrimaryTarget(), Exit(), AttackHostile(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Disconnect(), Send(), TcpConnectionEventHandler(), Receive(), Perpetuum.Network, ITcpConnection

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Factory(), if(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), DoTeleportAsync(), catch()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, foreach(), BuildScanResultPacket(), OnTargetScanned(), ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule, if()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, ApplySetEffect(), if(), Perpetuum.Robots.EquipmentSets, Update(), SetBonusEffectApplicator, foreach()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetRichestTile(), TargetRandomTile(), TargetPoorestTile(), TryInvokeStrategy()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnUpdate(), OnUnitEffectChanged(), AddLock(), AcceptVisitor(), OnEnterZone()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Generate(), ISplittableLootGenerator, GetInfos(), Perpetuum.Services.Looting, ILootGenerator, GetGenerators()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Format(), LogEventFormatter(), Log(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), GetHistory()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, WriteRobotPrices(), MarketRobotPriceWriter(), Update(), Perpetuum.Services.MarketEngine, foreach(), if()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifactLoots()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ExpiringLosHolder(), UnitVisibility(), Perpetuum.Units, if(), ResetLineOfSight(), GetLineOfSight()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI(), Update(), TryPriorityStrategy(), InitSelector(), if()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, foreach(), for(), ProcessEnquedAreas(), ProcessStuff(), PBSHighwayHandler(), if(), Init()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), RemoveFromContainer(), Perpetuum.Services.ItemShop, CreateTMCoin(), CreateASICoin(), AddInfoToDictionary(), if()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, if(), HandleRequest(), ItemShopBuy, Perpetuum.RequestHandlers, PerpetuumException(), using()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Command(), CheckArguments(), Perpetuum, if(), ToString(), foreach()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), SessionManager(), Stop(), if(), GetByAccount(), Add(), GetByCharacter()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CreateCorporationHangarStorage(), using()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, if(), AddProperty(), EnergyDispersionEventArgs(), EnergyDispersionModule(), ModifyValueByReactorRadiation()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddResearchCost(), AddEnablerExtension(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), AddTechTreeRow(), Initialize()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, using(), if(), HandleRequest(), foreach(), ExtensionRevert

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, GangSetRole(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), if()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, SetArea(), ILayer, SetValue(), GetArea(), GetValue()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, if(), VisitGravelLayer(), VisitMineralLayer(), GenerateMineralNode()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, Format(), LogMessage(), ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, HandleRequest(), GangLeave(), using(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Perpetuum.Services.Sessions, Stop(), Start(), WriteSessionCountToDb(), Update(), SessionCountWriter()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), Perpetuum.Zones.Terrains, SetFlags(), HasFlags(), Equals(), BlockingInfo()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromCurrentTime(), if(), Perpetuum.Services.Daytime, GameTimeInfo(), GetDayState(), FromTime()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TranslationsViewModel(), TryAddKey(), Save(), TryAddLanguage(), RemoveSelected(), Load(), Perpetuum.AdminTool.ViewModels

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), if(), MissionHandler(), SignalParticipationAsync(), foreach(), EnqueueMissionEventInfoLocally()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, MissionLogList, if(), RecordToMissionHistory(), GetMissionLog(), HandleRequest()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Remove(), if(), Clear(), CharacterExtensions(), Get()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, AcceptVisitor(), AddItem(), RobotInventory, RelocateItem(), SendUpdateToOwnerAsync(), Perpetuum.Robots, ReloadItems()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, Perpetuum.RequestHandlers.Zone, MixValues(), HandleRequest(), using(), RampSample, ZoneDrawRamp, PerpetuumException()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, PerpetuumException(), ZonePutPlant, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, Perpetuum.RequestHandlers.Zone, for(), HandleRequest(), if(), ZonePlaceWall, using()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, if(), HandleRequest(), SparkTeleportSet(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), using()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), if(), Perpetuum.RequestHandlers.Trades, catch(), HandleRequest(), CheckTradersAndThrowIfFailed()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, NpcLootSnapshot, NpcLootRow(), CreateNew()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, Perpetuum.AdminTool.Npc, PresenceLoad, while(), PresenceRepository(), LoadAllAsync(), LoadZoneSpawnPicksAsync()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Get(), foreach(), Perpetuum.Zones.NpcSystem.Flocks, LoadAllConfig(), Update(), PerpetuumException(), Insert()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Remove(), NotImplementedException(), Perpetuum, Get(), CachedReadOnlyRepository(), GetAll()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetActivePresence(), HasActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresences, GetNextPresence(), GetAllActivePresences()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, GetAll(), Perpetuum.Accounting, if(), CreateMtProductFromRecord(), Get()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter(), foreach(), AddSetThresholdViewModel(), if()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, foreach(), AddAutoMarketItemViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), MatchesFilter(), if()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), MissionSpot(), MissionSpotStat(), GetTerminalPositionsFromZone(), if(), GetRandomPointSpotsFromTargets()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, if(), using(), FittingPresetApply(), HandleRequest(), foreach()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AcceptVisitor(), AddProperty(), if(), MineDetectorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostModByED(), GetProductionCostByED(), ProductionCostReader(), Perpetuum.Services.ProductionEngine, ProductionCost, IProductionCostReader

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, Perpetuum.Modules.EffectModules, TargetPainterModule(), SetupEffect(), AcceptVisitor(), if(), AddProperty()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository.cs, Get(), ClearExpired(), IServerWideEpBonusRepository, GetForUpdate(), Save(), Perpetuum.Services.EventServices

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, Perpetuum.Zones, SendBeamsToPlayer(), foreach(), CreateAlignedDebugBeam(), builderAction(), for(), CreateSingleBeamToPositions()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), foreach(), AddFlockRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, if(), AddAutoMarketItemWindow(), OnAddClick(), InitializeComponent()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Invoke(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), Perpetuum.Tests.Regression, Issue033EmptyFlockTests()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, Perpetuum.Modules.EffectModules, if(), TargetBlinderModule(), SetupEffect(), AcceptVisitor(), AddProperty()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, PriorityQueue(), if(), Enqueue(), Perpetuum.Collections, TryDequeue(), while()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), if(), ComposeValue(), BitItem(), AttributeFlagsPickerViewModel()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateFromRecord(), NpcReinforcements(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), CreateNpcBossAddSpawn()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), RoamingPresence(), OnSpawned(), Log(), IRoamingPresence

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneDecorDelete, PerpetuumException(), if()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeSetOffer(), lock(), catch(), CheckTradersAndThrowIfFailed()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, if(), AddSetMemberWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, OpenSettings(), LoginViewModel(), switch(), LoginAsync(), Cancel()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ExtensionBonus(), Equals(), ToDictionary(), if(), Perpetuum.Services.ExtensionService, GetHashCode()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, AcceptSocketCallback(), Perpetuum.Network, Start(), if(), ListenerHelper(), catch()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, while(), switch(), Unequip(), SetRenewRequired(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, SetupEffect()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), Perpetuum.AdminTool.Templates, RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, return(), InsuranceHelper(), SendInsuranceListToCharacter(), IsInsured(), if(), DeleteInsurance(), DeleteAndInform()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), CalculateValue(), IsRelated(), if()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), using(), HandleRequest(), CorporationVoteCast, Perpetuum.RequestHandlers.Corporations, if()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, foreach(), SendEndProgressBar(), SendPacket(), SendStartProgressBar(), ToCharacters(), Perpetuum.Players.ExtensionMethods

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, DoHarvesting(), AcceptVisitor(), OnAction(), RemoteControlledHarvesterModule(), Perpetuum.Modules, if()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, ToString(), PayOut(), Perpetuum.Services.Insurance, InsuranceDescription, if(), InsurancePayOut()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, CreateNew(), ApplySnapshot(), PresenceSnapshot, Perpetuum.AdminTool.Npc, PresenceRow(), RefreshOriginalFromCurrent()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, LotteryItem(), WeightInfo(), PickRandomItem(), Perpetuum.Items, if(), AcceptVisitor()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, Perpetuum.Tests.Fakes.Data, if(), ArgumentException(), Empty(), FromRows(), foreach()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow(), InitializeComponent(), foreach(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, if(), CleanUp(), CharacterCleaner(), ProductionAbort(), Perpetuum.Accounting.Characters, MissionForceAbort()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), SearchForMissionOwnerAndSubmitKill(), Npc(), if(), EnqueueKill(), IsWalkable(), IsHostile()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), Perpetuum.EntityFramework, DeleteTreeButNotRoot(), DeleteTree(), foreach(), ForceUpdate()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), if(), Update(), Visit(), Perpetuum.Zones.NpcSystem.AI, TryActiveModule()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), while(), for(), default(), action(), Perpetuum, IsNullOrEmpty()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, foreach(), Stop(), Start(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Update(), InterzonePresenceManager()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, return(), IsAdminOrGm(), IsAny(), IsAnyPrivilegeSet()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), Perpetuum.Common, SubAmount(), ICentralBank, AddAmount(), CentralBank

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnCategoryFilterChanged(), AutoMarketOrdersViewModel(), catch(), RefreshAsync(), Translate(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, Perpetuum.RequestHandlers.Markets, MarketBuyItem(), if(), using(), ActivityEvent(), HandleRequest()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), using(), GateSetName, HandleRequest()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), if(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), HunterSelfDestructAI()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, switch(), if(), TeleportUse(), VisitMobileTeleport(), ValidatePlayer(), VisitTeleport(), TeleportPlayerValidator()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, if(), HandleRequest(), CorporationRentHangar(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Corporations

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Start(), catch(), foreach(), Perpetuum.Accounting, using(), Stop(), Update()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, BlurTerraformingOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), if(), foreach()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, ProduceDirection(), return(), SimpleTileTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), AcceptVisitor()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), Perpetuum.Zones.Training, return(), AcceptVisitor(), if(), GetTrainingCorporation()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, lock(), LoadPlayerAndSendReply(), if(), OnQueueChanged(), SendReplyCommand(), while(), ZoneEnterQueueService()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), using(), Perpetuum.RequestHandlers.TechTree, TechTreeDonate(), foreach(), HandleRequest()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, DockAll(), catch(), using(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll(), ZoneUnitReader(), catch(), CreateUnit()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, Perpetuum.Items.Templates, if(), CreateRobotTemplateFromRecord(), GetAll(), Get()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, AcceptVisitor(), RemoteControlledDrillerModule(), Perpetuum.Modules, OnAction(), if(), DoExtractMinerals()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, MissionStartForRequest(), AdminMissionStartByRequest(), using(), StartMission(), while(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartAsync()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, AddLanguageWindow(), if(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, RobotTemplateAdd(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, using(), HandleRequest(), if()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), Perpetuum.Groups.Corporations, GetAnyInfoDictionary(), FlushCache(), Get(), LoadCorporateInfo()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, Perpetuum.RequestHandlers, if(), RedeemableItemRedeem(), using(), foreach(), HandleRequest()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, HandleRequest(), CorporationVolunteerForCeo(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, if()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), CalculateValue(), if(), AddEffectModifier(), ApplyEffectModifiers()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, foreach(), EquipModule(), ChangeModule(), return(), InitModules(), if(), IsRobotNotAllowed()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, var(), return(), while(), Perpetuum.AdminTool.Export, ParsePartIds(), ExportAsync(), PartRef()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Create(), AcceptVisitor(), InfiniteBoxContainer, return(), Perpetuum.Containers, if()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, BuildScanArtifactResultPacket(), Visit(), Perpetuum.Zones.Scanning.Scanners, using(), foreach(), CreateArtifactScanner()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, GangDelete(), HandleRequest()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, if(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, if(), switch(), return(), Perpetuum.Bootstrapper.Modules, NpcsModule, Load()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnPropertyChanged(), Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect(), PBSEffectEmitter, GetTargetUnits(), foreach(), CollectCoreConsumption()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, catch(), CanRefresh(), AutoMarketRawMaterialsViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), foreach(), OnIsLoadingChanged()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), IMineralNodeRepository, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll(), Delete()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, GetRandomTargetPosition(), TeleportDescription, ToDictionary(), Perpetuum.Zones.Teleporting, if(), IsValid()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Add(), NpcSafeSpawnPointsRepository(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete(), GetAll()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, Perpetuum.Tests.Unit, A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), SessionDiagnosticsTests, A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, ContainerLogEntry, and(), ClearLog(), Perpetuum.Containers, LogsToDictionary(), SaveToDb(), in()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), IExtensionReader, Perpetuum.Services.ExtensionService, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, if(), BuildPath(), CombatDroneAI(), while(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), SetLock()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnAddClick(), InitializeComponent(), NpcLootView(), OnSaveClick(), while(), Perpetuum.AdminTool.Views, OnReloadClick()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): EPBonusEventService.cs, Start(), Update(), GetTimeRemained(), GetBonus(), Activate(), CalculateNextState(), Perpetuum.Services.EventServices

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, Perpetuum.RequestHandlers, ReturnCorporationOwnderItems(), if(), using(), HandleRequest(), foreach()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), Remove(), catch(), AutoMarketTradeListViewModel(), AddItem(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks, using(), SparkSetDefault(), if()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, PopRelic(), SetOutpost(), SAPRelic, if(), BuildAndAddToZone(), Perpetuum.Services.Relics

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Get(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, GetAllByAccount(), Perpetuum.Accounting.Characters, GetAll()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, OnPeriodOver(), CreateSuccessBeam(), using(), CreateInteractionBeam(), catch(), AcceptVisitor()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): Robot.cs, if(), ResetTimer(), StopAllModules(), InitComponents(), CheckEnergySystemAndThrowIfFailed(), foreach(), GetRobotComponent()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithFalloff(), WithSourcePosition(), WithOptimalRange(), if(), WithAttacker(), WithExplosionRadius(), WithDamage()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), TechTreeService(), Perpetuum.Services.TechTree, GetInfo(), AddInfoToDictionary()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Reset(), Update(), ToString(), TimeTracker(), Extend(), Perpetuum.Timers

### Community 719 - "Entity (Community 719)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, NotImplementedException(), Insert(), Update(), Perpetuum.Groups.Corporations, Delete(), CreateVolunteerCEOFromRecord(), Get()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetDestinationZones(), Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap, MobileTeleportZoneMapCache(), foreach(), GetAll()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, OnSaveClick(), RobotTemplateRelationsView(), while(), InitializeComponent(), OnAddClick(), OnReloadClick()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterPatrolAI(), ToHunterSelfDestructAI(), ToHunterRetreatAI(), HunterDroneAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, SetBalance(), OnCommited(), GetBalance(), CorporationWallet(), OnBalanceUpdating()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SendQueueInfoToWaitingClients(), while(), SignInInfo(), lock(), DequeueAccountInfo(), if(), LoginQueueService()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), GetPresences(), Factory(), OnPresenceExpired(), LoadAll()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, CreatePresenceConfigurationFromRecord(), Get(), Perpetuum.Zones.NpcSystem.Presences, if(), GetAll(), PresenceConfigurationReader

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Perpetuum.Robots.EquipmentSets, EquipmentSetBonusCalculator(), Compute(), foreach(), EquipmentSetBonusResult()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), if(), DisplayException(), catch()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), BuildSnapshot(), ConnectionSettingsViewModel(), Perpetuum.AdminTool.ViewModels, Save()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), ToString(), ToDictionary(), OnMemberDead(), GetNextSpawnTime(), GetRespawnTime(), Perpetuum.Zones.NpcSystem.Flocks

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, foreach(), Perpetuum.AdminTool.Entities, if(), Describe(), CategoryFlagsCatalog(), Entry()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), HandleRequest(), GangKick()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, Perpetuum, LineTo(), if(), IsInRange(), for(), GetAngle()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, if(), using(), MineralScanResultMove, foreach(), HandleRequest()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, if(), Undock, PerpetuumException(), CheckUndockConditionsAndThrowIfFailed(), HandleRequest()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), Perpetuum.AdminTool.Economy, while(), LoadConfigAsync(), EconomyInsuranceRepository(), LoadPricesAsync()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Add(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), ISafeSpawnPointsRepository, Delete()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), RemovePlayerInfo(), GetPlayersInSAPRange(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, if(), DoDecay(), OnUpdate()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, OnModuleUse(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), IncrementPlayerScore(), AppendTopScoresToPacket()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetTargetDefinition(), SetComponentsFromRunningTargets(), ToString(), ToDictionary(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), AddSetThresholdWindow(), OnAddClick()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), Sender(), HandleRequest(), AddSafeSpawnPoint(), if()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, Perpetuum.Containers, PerpetuumException(), CheckCapacityAndThrowIfFailed(), AddItem(), AcceptVisitor(), GetMaximalQuantity()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, Rollback(), SetValue(), Prepare(), GetValue(), Commit(), Perpetuum.Data

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), HandleRequest()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), SparkHelper(), SetSparkState(), UnlockSpark(), if()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.29
Nodes (7): IState.cs, _onUpdate(), IState, Perpetuum.StateMachines, _onExit(), _onEnter(), Create()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), if(), InitializeComponent(), EconomyInsuranceView(), Perpetuum.AdminTool.Views

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic(), ArenaRelic, if()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): Zone.cs, foreach(), UpdateUnits(), UpdateSessions(), UpdatePlayerPresence(), if(), MeasureUpdate()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, GetAll(), foreach(), DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), CorporationInviteReply(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetAccess, HandleRequest(), if()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), if(), AccountGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, PerpetuumException(), Perpetuum.RequestHandlers, if(), HandleRequest(), AccountConfirmEmail()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), AcceptVisitor(), if(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, ArtifactLootItems(), GenerateLoot(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, if()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), IPresenceManager, Perpetuum.Zones.NpcSystem.Presences, CreatePresence(), AddPresence()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, EnergyStateFactory(), PBSArmorRepairerNode(), if(), foreach(), ActiveEnergyState(), WarmUpEnergyState()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, IZoneUnitRepository, Delete(), Insert(), Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationSetMembersNeutral()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnAction(), AddProperty(), Perpetuum.Modules, AcceptVisitor(), ModifyValueByReactorRadiation(), OnError()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, ClearPlantBlocking(), IsBlocked(), IsPassable(), for(), if(), DamageToPlantOnArea()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): Trade.cs, SendFinishCommand(), Factory(), Perpetuum.Services.Trading, GetItems(), SetOffer(), TransferItems()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, DoHarvesting(), if(), CreateBeam(), LargeHarvesterModule(), Perpetuum.Modules, catch()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddTemplateRelationRowWindow()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, ProductionLineStart(), using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnTakeOver(), Perpetuum.Zones.Intrusion, OnDamageTaken(), IncrementPlayerScore(), foreach(), IncrementNpcScore()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateSapAttackersSpawn(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackersRepository, SapAttackers()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, Perpetuum.RequestHandlers.Corporations, using(), if(), CorporationDropRoles, HandleRequest()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), GangInviteInfo(), ForceRemove(), Perpetuum.Groups.Gangs, Update()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), Perpetuum, IsBetween(), return(), ToString(), GetHashCode()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), CleanupAllAttackers(), UpdateAggro(), NpcReinforcementSpawner(), if(), foreach()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, if(), SetParameter(), foreach(), Execute(), DbQuery(), ExecuteHelper()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), HandleRequest(), if(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, CoreBoosterModule(), if(), OnAction(), ConsumeAmmo()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), Perpetuum.Modules, ArmorRepairerBaseModule(), ArmorRepairModule(), AddProperty(), AcceptVisitor()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, Identifier(), Of(), OfNullableInt(), OfNullableLong()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, HandleRequest(), ProductionLineSetRounds(), if(), using(), Perpetuum.RequestHandlers.Production

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), ZoneNpcFlockSet(), HandleRequest()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), IntrusionSAPGetItemInfo, if()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using(), if(), PBSSetStandingLimit

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), foreach(), while(), for(), LayerFileIO(), CreateTerrainDataFilename()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetGroupInfos(), GetNodes(), GetPrices(), TechTreeInfoService, Perpetuum.Services.TechTree

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor(), ModifyValueByReactorRadiation(), AddProperty(), OnError()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), PresenceFlocksWindow(), OnReloadClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, HandleRequest(), using(), MissionDeliver(), Perpetuum.RequestHandlers.Missions, if()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using(), ProductionRemoveFacility()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, HandleRequest(), GetDefinitionConfigUnits(), GetDefinitionConfigDict(), return(), Perpetuum.RequestHandlers

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, return(), UnitHelper(), if(), GetAllPublicDockingBases(), CreateUnit(), DockingBaseHelper()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, HasValue(), Perpetuum.AdminTool.Translations, if(), OnPropertyChanged()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, Seconds(), DescribeStaleLogin(), DescribeCensus(), DescribeClosing(), Perpetuum.Services.Sessions

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartRandomMission(), SelectAndStartConfigMission(), TriggeredMissionStart(), GetFinishedAndLastMissions(), PerpetuumException(), if()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), FromRecord(), if(), MissionResolveInfo, Perpetuum.Services.MissionEngine.Missions

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, if(), EnumIntConverter, Convert(), ConvertBack()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, AddNewEntityName(), Add(), Clear(), ChangeQueue

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarPayRent, if()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, using(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), HandleRequest(), FittingPresetSave()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, if(), Perpetuum.RequestHandlers.Characters, using(), HandleRequest(), CharacterDelete()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), CharacterWizardData(), Perpetuum.RequestHandlers.Characters, LoadCwData(), HandleRequest()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), KioskInfo

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), CalculateCorePerTick(), Perpetuum.Modules.EffectModules, StealthModule(), AddProperty()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), if(), PBSRenameNode, HandleRequest()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), using(), HandleRequest(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, PerpetuumException(), ItemShopList(), HandleRequest(), if()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), DoSpawning(), if(), DoBeams(), CheckReinforcements(), OnSpawning()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Perpetuum.Tests.Unit, Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), Two_flags_on_one_account_with_no_session_are_both_counted(), The_census_takes_a_reading_as_soon_as_it_starts(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), A_flag_whose_account_has_no_session_is_counted_as_orphaned()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport(), VisitTeleport(), VisitMobileTeleport()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), SelectMany(), ToDictionary(), Perpetuum.Zones.Teleporting, if()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, foreach(), RemoveTechTreeRow(), RemoveResearchCost(), RemoveEnablerExtension(), if(), HasDuplicatePointTypes()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetTargetZone(), SetTargetTeleport(), SetType(), SetSourceTeleport(), SetSourceZone()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), The_insurance_price_recalculation_procedure_exists(), Perpetuum.Tests.Integration.Data, InsuranceQueryTests

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, catch(), HandleRequest(), MarketGetInfo, foreach(), Perpetuum.RequestHandlers.Markets

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), if(), FieldTerminalInfo

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, Clearing_stale_flags_reports_how_many_it_cleared(), Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_says_nothing_when_none_were_set(), StaleOnlineFlagsTests(), Perpetuum.Tests.Unit

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, if(), Perpetuum.RequestHandlers.Extensions, using(), ExtensionBuyEpBoost(), HandleRequest()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, OnStateChanged(), Perpetuum.Host, if(), catch()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), AnonymousObserver(), _onError(), _onCompleted(), Perpetuum.Reactive

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Generate(), foreach(), CompositeLootGenerator(), Perpetuum.Services.Looting, GetInfos()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, IsActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, SetActivePresence(), DeactivatePresence()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), if(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), NewTemplateWindow(), InitializeComponent()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using(), TakeTransportAssignment(), TransportAssignmentTake

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, if(), using(), HandleRequest()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, CalculateEp(), GathererModule(), if(), OnGathererMaterial(), Perpetuum.Modules

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, MarketFlush(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), using()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, if(), ItemShop(), GetAll(), PerpetuumException(), UpdateGlobalPurchaseCount(), CheckStanding()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), Refresh(), LoadAsync(), SeasonStatisticsViewModel(), Perpetuum.AdminTool.ViewModels

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if(), AccountUnban()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Update(), ToAttackCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), using(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentWithMirrorAndTurns(), if(), foreach()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, for(), FindMyStructure(), ReadMissionInProgressByRecord(), switch(), if(), foreach()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, catch(), ZoneDrawDecorEnvByDef, foreach()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetRegisteredCharacters(), GetMaxRegisteredCount(), Perpetuum.Zones.PBS, ReloadRegistration()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert(), DefaultZoneUnitRepository()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), Prepare(), Perpetuum.Zones.Terrains.Terraforming, TerrainDegradeOperation(), DoTerraform()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, CommandDelegate(), IsAdminCommand(), TryParseAdminCommand(), Perpetuum.Services.Channels.ChatCommands, IsAdmin(), commandMethod()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, for(), action(), Perpetuum, using(), if()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, AcceptVisitor(), GetKioskInfo(), Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures, if()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), catch(), ZoneDrawAllDecors

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneForceDeconstruct, HandleRequest(), if()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcSetSafeSpawnPoint, using()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, foreach(), GetEnumDictionary(), DistanceConstants, if(), Perpetuum.Zones

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.29
Nodes (7): LandMine.cs, CheckDeploymentAndThrow(), OnDead(), IsDetected(), if(), GetThis(), UpdateVisibility()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, ToBytes(), Parse(), Message()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, IArtifactReader, GetArtifacts(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), ListEnvironmentDescriptions(), IEnvironmentHandler, Perpetuum.Zones.Environments, SampleEnvironment()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, HandleRequest(), Perpetuum.RequestHandlers, ForceDockAdmin(), using(), ForceDock

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, LoadAsync(), catch(), OnPropertyChanged(), ShowPackagesPanel(), NewSeason(), NavigateToSeason()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), OnModuleDefinitionChanged(), CategoryFlagsMask(), while()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), PresenceFlocksViewModel(), foreach(), catch(), Perpetuum.AdminTool.ViewModels

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), Remove(), IIndustrialValueManager

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, if(), NpcBossInfoBuilder(), CreateBossInfoFromDB(), GetBossInfoByFlockID(), Perpetuum.Zones.NpcSystem

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnSpawned(), foreach(), if(), OnPresenceExpired(), OnUpdate()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Perpetuum.Threading.Process, IProcess, Update(), Start(), Stop()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithPosition(), WithSourcePosition(), WithDuration(), WithTargetPosition(), if(), BeamBuilder()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Get(), ZoneStorage, Perpetuum.Zones, return(), GetNameByZoneId()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), AcceptVisitor(), ToDictionary(), if()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountBan(), if(), PerpetuumException()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), SetFlag(), Perpetuum.ExportedTypes, HasFlag(), EntityAttributeFlags()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentOpen, HandleRequest(), if(), foreach()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), foreach(), CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, if()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), if(), InitializeComponent(), AutoMarketView()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, RiftSpawnPositionFinder(), if(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, while(), Update()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterCheckNick()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountOpenCreate()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), BuildStatusMessage(), ExpiringPBSDockingBase(), if(), SendMailStatusAsync(), using()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, TryUseStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, if(), Perpetuum.RequestHandlers.Zone, ZoneRestoreOriginalGamma, HandleRequest(), for()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, Perpetuum.RequestHandlers.Socials, SocialBlockFriend, HandleRequest(), using(), if()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, MissionReset(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if(), using()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), Perpetuum.Items, Pack(), if(), foreach(), ItemPacker

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, Perpetuum.RequestHandlers.Zone, if(), using(), ZoneSetReinforceCounter, HandleRequest()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, HighScoreService, GetHighScores(), GetCharacterHighScores(), UpdateHighScore(), where(), Perpetuum.Services.HighScores

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), PBSSetReimburseInfo, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), IAccountRepository, Perpetuum.Accounting, Get(), GetBySteamId()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetAlive(), if(), incrementLifeSpan(), using(), SetLoots(), PopRelic()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, Perpetuum.Groups.Corporations, BuildCommand(), CorporationTransactionLogger, if(), values()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Perpetuum, Max(), Min(), DivideTicks(), Divide(), Average()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, values()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), AddProperty(), foreach(), Module(), if(), ApplyRobotPropertyModifiers()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), if(), foreach(), RandomFlockSelector(), Perpetuum.Zones.NpcSystem.Presences

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, if(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), ZoneCleanBlockingByDefinition()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, PerpetuumException(), BuildCommand(), if(), Perpetuum.Common.Loggers, Log()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), TechTreeResearch, HandleRequest(), foreach(), Perpetuum.RequestHandlers.TechTree

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, if(), GangRepository(), foreach(), NotImplementedException(), PerpetuumException(), InsertMember()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, OnGangDisbanded(), Perpetuum.Groups.Gangs, Stop(), GetInvites(), RemoveInvite(), foreach()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, for(), ToDictionary(), if(), Perpetuum.Services.Relay

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), Factory(), while(), MiningLogEntry, Update(), Perpetuum.Zones

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests, The_connection_string_comes_from_perpetuum_ini(), The_database_accepts_a_connection(), Perpetuum.Tests.Integration.Infrastructure, Writes_are_disabled_unless_explicitly_allowed()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel(), OnFilterChanged(), MatchesFilter(), Perpetuum.AdminTool.ViewModels, if()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, EconomyNicFlowView(), Perpetuum.AdminTool.Views, await(), OnFirstLoaded(), InitializeComponent()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Perpetuum.Items, Activate(), if(), RespecToken, PerpetuumException()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Initialize(), ServerWideEpBooster, Perpetuum.Items, Activate()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Contains(), IThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, ToDictionary(), CorporationDocument(), DeleteAllRegistered(), CorporationDocumentConfig(), if(), foreach()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), OnCreateClick(), Perpetuum.AdminTool.Views, OnCancelClick(), NewEntityWindow()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Init(), WriteToSql(), Factory(), for(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, while(), fixed(), Update(), if(), Perpetuum.Threading

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), GetPlayer(), Perpetuum.Zones, GetPlayerOrThrow(), SendMessageToPlayers(), ToPlayerOrGetOwnerPlayer()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitOreLayer(), CompareTo(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), Create(), TryUseStrategy()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), OnTick(), CoTEffect, Perpetuum.Zones.Effects, SetCorePerTick()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), IZoneEffectHandler, AddEffect(), OnEnterZone()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Argument(), Perpetuum, if(), PerpetuumException(), Check()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, ToCharacter(), foreach(), if(), GetCharacterIDs()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), Delete(), cast(), GetAll(), FlockConfigurationRepository()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), EntityDefaultOptions(), Perpetuum.EntityFramework, Position(), return()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetCommon(), GetAllByDockingBase(), GetAllByCharacter(), ISparkTeleportRepository, Perpetuum.Services.Sparks.Teleports

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, ProximityProbeRemove, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), AdvanceTarget_WithQuantity(), WriteSuccessLog(), PerpetuumException(), MissionTargetInProgress(), Advance_SimpleTarget()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), GetInvite(), Perpetuum.Groups.Gangs, RemoveInvitesByGang(), if()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), IHighScoreService, Perpetuum.Services.HighScores, GetHighScores(), GetCharacterHighScores()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), FindUnsupportedKeywords(), Perpetuum.Data, if(), foreach()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, return(), if(), CalculateBufferOffset(), DisplaySlopesFromBuffer(), FillBufferWithCurrentAltitude(), ExecuteTerraforming()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, switch(), return(), HandleRequest(), GetMyKillReports

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, AddTrade(), Perpetuum.Services.Trading, ITradeService, GetTrade(), ClearTrade()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, InvalidOperationException(), Perpetuum.Tests.Integration.Infrastructure, OpenConnection(), if(), DatabaseFixture()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, InitializeComponent(), OnReloadClick(), PackagesView(), Perpetuum.AdminTool.Views, if()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), if(), Update(), Perpetuum.Services.Daytime, OnSubscribe(), Subscribe()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, foreach(), if(), AddMany(), AddWithStack()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ScoringModeOption(), ActivityTypeOption(), foreach(), if(), OnPropertyChanged(), ValidateStep1()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAveragePrice(), Factory(), GetDefaultPrice(), GetAverageWorldPriceByComponents(), LoadPrices(), Perpetuum.Items

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, SocialDeleteFriend, HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, using()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetBaseEid(), Perpetuum.Services.MarketEngine, InsertAveragePrice(), IsVisible(), CreateCollector(), GetAveragePriceByMarket()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, foreach(), TimerList, Add(), Update()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, foreach(), ItemRepairer, Visit(), Repair()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), foreach()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, if(), HandleRequest(), ZoneGetZoneObjectDebugInfo(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorSet, if(), PerpetuumException(), HandleRequest()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), LoginWindow()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), AppSettingsStore, Save(), Load(), Perpetuum.AdminTool.Settings

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), Perpetuum.AdminTool.Export, ExportScriptViewModel(), if(), CopyToClipboard()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, CachedTechTreeService(), GetUnlockedNodes(), NodeUnlocked(), AddInfoToDictionary()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using(), ProductionInsuranceBuy()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Insert(), GetAll(), Get(), CharacterFittingPresetRepository()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), AccountDelete(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, foreach(), HandleRequest(), if(), ChannelCreateForTerminals()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), Perpetuum.Groups.Gangs, IGangInviteService, AddInvite(), GetInvites()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), Insert(), Perpetuum.Zones.Teleporting, UpdateActive(), ITeleportDescriptionRepository

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), GetNoticedUnits(), AcceptVisitor(), UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, ProximityProbe

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), CombatPrimaryLockSelectionStrategySelector(), Build(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), AddInfoToDictionary(), NodeUnlocked(), Perpetuum.Services.TechTree, ITechTreeService

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): Logger.cs, Exception(), DebugWarning(), Perpetuum.Log, Logger(), Error(), DebugInfo()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, CreateMemberInZone(), RespawnAllDeadNpcs(), Log(), ModifyRespawnMultiplier(), if(), NormalFlock()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, GetConstructionAmmoLootOnDeconstruct(), Perpetuum.Zones.PBS, ComputeAmountOnDead(), GetByTargetDefinition(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDeconstruct()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, HandleRequest(), if(), Perpetuum.RequestHandlers, using()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, using(), SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetDelete, HandleRequest()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, HandleRequest(), BaseListFacilities(), switch(), if(), Perpetuum.RequestHandlers

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, IsArmed(), Perpetuum.Zones.Effects, if(), Arm(), Detonate()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), GetAllActivePresences(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, GetActivePresence(), HasActivePresence()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneDrawBlockingByEid(), HandleRequest()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), AnonymousDisposable(), Perpetuum.Threading, Dispose(), if()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RefreshFilter(), catch(), OnPropertyChanged(), RebuildPickItems(), if(), foreach()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, while(), EnqueueHarvestLog(), Factory(), HarvestLogEntry, Perpetuum.Zones, Update()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Update(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), FromDictionary(), Factory(), action(), Perpetuum.Zones.NpcSystem.Flocks, WithIDGenerator()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), CreateEffect(), UpdateAllProperties(), ShieldHardenerModule(), Perpetuum.Modules.EffectModules

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, InDoubt(), Commit(), Perpetuum.Data, Prepare(), Rollback(), _onCommit()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuraceFacility(), if(), return(), GetInsurancePrice(), foreach(), InsuranceBuy()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateLongIDGenerator(), CreateIntIDGenerator(), LongIDGenerator(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, AcceptVisitor(), if(), Equals(), TerrainLock(), Perpetuum.Zones.Locking.Locks

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckPvpState(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, GenerateArtifacts(), CompositeArtifactGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators, AddGenerator()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetNpcLootInfos(), Perpetuum.Services.Looting, ILootService, GetIntrusionLootInfos(), GetFlockLootInfos()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Clear(), CopyTo(), ContainsKey(), TryGetValue(), Perpetuum.Collections, Contains()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), Visit(), ProcessNpcThreats()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, NotifyListeners(), PublishMessage(), if(), EventListenerService(), catch(), lock()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), RobotTemplateRequestHandler(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), if(), AcceptVisitor(), ArmorHardenerModule, Perpetuum.Modules.EffectModules

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, if(), Perpetuum.Modules, foreach(), OnAction(), NeuralyzerModule()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnTick(), InvulnerableEffect, OnRemoved(), if(), Perpetuum.Zones.Effects

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), if(), CheckInactivePlayers(), foreach(), CheckPlayersInRange(), UpdatePlayerScores()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, ProfitingOwnerSelector, if(), Perpetuum.Services.MarketEngine, GetProfitingOwner(), Visit()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow(), OnConfirmClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), switch(), Log(), Perpetuum.Log.Loggers, lock()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, BaseGetMyItems(), if(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, if(), RegisterCreator(), TryCreate(), Perpetuum

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, PerpetuumException()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly(), foreach(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendDrawFunctionFinished()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, Perpetuum.Zones.PBS.Reactors, GetDebugInfo(), PBSActiveObjectAction(), FeedWithItems(), ToDictionary(), CoreFromEnergyWell()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, foreach(), DiscordIntegrationMessage(), LeaveChannel(), UpdateChannel(), if(), ChannelManager()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, CorporationSearch, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, for(), DirectPresence(), LoadFlocks(), CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, _flockConfigurationBuilderFactory()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation(), if(), AcceptVisitor()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), using(), switch(), TryGetRobotFromZone()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), AddProperty(), AcceptVisitor(), CanApplyEffect(), OnApplyingEffect()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, Perpetuum.Zones.Teleporting, if(), GetWorldTargets(), foreach(), TeleportWorldTargetHelper()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, if(), MissionStart()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), LineOfSight(), CylinderIntersection(), Perpetuum.Zones, GetAltitude(), LOSResult

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostMill, OutpostRepair, OutpostRefinery, OutpostPrototyper, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), OnNameChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnItemCountChanged()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Heuristic(), _calculator(), Calculate(), Perpetuum.PathFinders

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), SeasonDetailView(), OnBackClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterRetreatAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterSelfDestructAI(), Enter()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, using(), if(), HandleRequest(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, AddProperty(), CheckAccuracy(), Perpetuum.Modules.Weapons, GetDamageBuilder(), FirearmWeaponModule()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, SetupEffect(), OnError(), OnApplyingEffect(), CanApplyEffect(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, if(), PBSSetTerritoryVisibility, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, InitializeComponent(), OnCancelClick(), OnOkClick(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, DeleteFromDb(), Converter, Convert(), Perpetuum.Groups.Corporations.Applications, InsertToDb(), GetAllByCharacter()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, foreach()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, if(), SignInSteam(), Perpetuum.RequestHandlers, PerpetuumException(), LoadAccount()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, foreach(), SettingsLoader(), Perpetuum.Common, if(), LoadSettingsFromFile()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, if(), Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), IsMatchingWithItem(), RandomResearchKit()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), ToAggressorAI(), UpdateHostile(), Exit(), Update()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), AddNpcLootRowWindow(), OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnCancelClick(), OnAddClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), Perpetuum.RequestHandlers.Characters, CharacterSearch, HandleRequest()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, Perpetuum.Zones.Terrains, if(), IsValidPosition(), for()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), Perpetuum.Zones.NpcSystem.Presences, Get(), IPresenceConfigurationReader

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), AlarmSwitch(), RegisteredPlayer(), OnPeriodOver(), if()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Account, ForceConfirmEmail(), Perpetuum.Accounting

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Factory(), Scanner(), OnMineralScanned()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), HandleRequest(), GetMarketState()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, if(), PublishCommittedState(), RestoreFromDatabase(), EPBonusEventService(), lock()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), HandleRequest(), MissionSpotUpdate

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet, using()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckPvpState(), CheckFieldTerminalRange(), CheckCombatState(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, HandleRequest(), StandingList(), Perpetuum.RequestHandlers.Standings, if()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, CorporationPayOut, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), HandleRequest(), EpForActivityDailyLog, Perpetuum.RequestHandlers

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate(), HandleRequest(), using()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, HandleRequest(), GetZoneConfigDictionary(), GetZoneInfo(), Perpetuum.RequestHandlers

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers, using()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), Perpetuum.RequestHandlers, RedeemableItemActivate(), HandleRequest()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, if(), catch(), using(), RecalculatePricesAndRenewOrders(), Init()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), SetDecor(), if(), return(), catch()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, if(), Build(), EffectPacketBuilder()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), ServerInfoService(), if(), Perpetuum.Services.Relay

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, HandleRequest(), ProductionRepair(), using(), Perpetuum.RequestHandlers.Production

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, using(), HandleRequest(), MissionAdminTake()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), if(), WriteLog(), GetHashCode(), PBSConnection()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, LimitedBoxContainer, Perpetuum.Containers, if(), AcceptVisitor()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Visit(), Unpack(), Perpetuum.Items

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), GetRandomPos()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Perpetuum.StateMachines, Update(), FiniteStateMachine, ChangeState()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, if(), catch(), PathFindService(), while(), lock()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), if(), ToEnumerable(), return(), GetNames()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, IRoamingPathFinder, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), FindSpawnPosition()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, Create(), AggressiveBehavior(), switch(), RemoteControlledTurretBehavior()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), Start(), GangInviteService(), AddInvite(), if()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, if(), foreach(), ItemPriceHelper(), PriceCalculator(), Visit()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, Perpetuum.RequestHandlers.Zone, ZoneFillGroundTypeRandom, HandleRequest(), IsGroundTypeFilled(), PickRandom()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneMakeGotoXY()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, Perpetuum.Modules.Terraforming, using(), OnAction(), CreateBeam(), ConsumeAmmo()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCloseClick()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Log(), DelegateLogger(), _logger(), Perpetuum.Log.Loggers

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, WithinRangeOfNPCBase(), InitStateMachine()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, if(), HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, ZoneKillNPlants, if(), HandleRequest()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), RequestInfiniteBox, Perpetuum.RequestHandlers, HandleRequest()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), OnFlockRemoved(), InterzonePresence(), OnPresenceExpired(), if()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, HandleRequest(), CorporationRename(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, using(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder, HandleRequest()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, using(), MailOpen, HandleRequest()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, BaseGetInfo()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeAllLockedEpByCommand(), using()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetName

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, Perpetuum.Tests.Fakes.Sessions, Update(), FakeAccountRepository(), GetBySteamId(), Insert()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if(), AcceptVisitor()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, switch(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, GetHashCode(), FromLength(), ToString(), return(), Perpetuum

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, ToHomeAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter(), FillModuleActivators()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), Perpetuum.Modules, AddProperty(), ApplyMiningAmountModifier(), CalculateValue()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, MarketCleanUp(), foreach(), HandleRequest()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, Init(), GetAll(), CachedRobotTemplateReader()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Grid, Perpetuum.Collections.Spatial, CalculateGridSize()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, ContainerLogger(), WriteLog(), AddLogEntry(), if(), foreach()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, GetNews, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Perpetuum.Builders, builder(), Build()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, PresenceManager(), foreach(), AddPresence(), CreatePresence(), if()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication, HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ToString(), Threat(), Multiply()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, EnableSelfTeleport()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, HandleRequest(), if()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, if(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, HandleRequest()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, new(), AutoMarketRepository(), while(), if(), using()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadThresholdsAsync(), LoadAggregateFieldsAsync()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), TrainingZoneArtifactRepository

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionFreeLockedEp(), HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, Init(), RandomFlockReader

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), ExtensionInfo(), ToDictionary(), Perpetuum.Services.ExtensionService

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates, while()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), Update(), WasExtensionPointsCheckToday()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Build(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): Observer.cs, Observer, Subscribe(), Dispose(), OnError(), Perpetuum.Reactive

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationMyStandings()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), JumpAnywhere(), Perpetuum.RequestHandlers.Zone, using()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), ValidateMissionObjectLocations(), if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawBeam

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, ProductionUnrepairItem, HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetThis(), if(), GetVisibleUnits(), UpdateVisibility()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Perpetuum.Collections.Spatial, while(), for(), Query(), foreach()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, if(), ActiveEnergyState(), EnergyStateFactory(), WarmUpenergyState(), PBSFacilityUpgradeNode()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, Perpetuum.Zones.Blobs, ApplyBlobPenalty(), UpdateBlob(), IBlobHandler

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, NullMovement, Update(), Start()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), foreach(), CompositeLogger(), Perpetuum.Log.Loggers

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), lock(), if(), Perpetuum.Tests.Infrastructure

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, CorporationForceInfo, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), HandleRequest(), CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), SendReimburseInfo(), Perpetuum.RequestHandlers, PBSGetReimburseInfo

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Update(), Perpetuum.Groups.Corporations, foreach()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), HandleRequest(), SendReimburseInfo(), Perpetuum.RequestHandlers

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Gift(), Perpetuum.Items, LootInfo(), Open()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, while(), LoadAllAsync(), NpcLootRepository()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneItemShopBuy

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), Activate(), AcceptVisitor(), GetTeleportDescriptions()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), foreach(), IsRelated(), AddEffectModifier()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), var(), while()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), GetAggregateFields(), Perpetuum.RequestHandlers, LoadAggregateInfos()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinEntryDelete(), HandleRequest()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, catch(), HandleRequest(), foreach(), StackTo

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, Perpetuum.Tests.Unit, PlantRule_Health_ClampedToByteRange(), PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRuleTests

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, if(), Visit(), OnMineralScanned()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, using(), HandleRequest(), ChannelCreate()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Start(), Stop(), Perpetuum.Threading.Process, if()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), Init(), Perpetuum.Zones.PBS.ProductionNodes, OnSave(), OnConnectionCreated()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, switch(), Perpetuum.Groups.Corporations, GetOrAddCorporation(), HandleCorporationCommand(), Factory()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), UpdateControlInfoWithinRange(), ProcessCircleHardEdge(), if(), for()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), MineralLayerVisitor, Perpetuum.Zones.Terrains.Materials.Minerals, LayerVisitor, VisitGravelLayer()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationCeoTakeOverStatus()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): Wallet.cs, GetBalance(), OnCommited(), Wallet(), Perpetuum.Wallets, ToString()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), ArtifactLoot(), IArtifactLoot, Perpetuum.Zones.Artifacts

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, Generate(), NullLootGenerator, GetInfos()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), Perpetuum.RequestHandlers.Production, ProductionCancel(), HandleRequest()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Activate()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, ToString(), GetHashCode(), if(), int()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToString(), ToDictionary()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), ProductionPrototypeStart(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), if(), MissionArtifactGenerator()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, if(), Perpetuum.Zones.Beams, GetBeamDelay(), GetBeamByDefinition()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), _formater(), DelegateLogEventFormatter(), Perpetuum.Log.Formatters

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, ICharacterExtensions, Perpetuum.Services.ExtensionService, Remove(), Get()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, fixed(), Perpetuum.Network, SetKeepAlive(), catch()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, Perpetuum.Zones.Terrains, LayerAreaUpdated(), LayerUpdated()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, ITechTreeInfoService, GetNodes()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, GetNodes(), GetGroupInfos(), CachedTechTreeInfoService()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, HandleRequest()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment, HandleRequest()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, ProximityProbeSetName(), using(), HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), MineralScanResultUploadFromItem

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), MineralScanResultCreateItem, Perpetuum.RequestHandlers

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), HandleRequest(), Perpetuum.Host.Requests, IRequestHandler

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), OnCharacterLogin(), Perpetuum.Services.Seasons, ISeasonService

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), GenerateDeliveryHelpers(), DeliverMissionByRequest(), DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, GetCredit(), SetCredit(), CharacterCreditService

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, if(), HandleMessage(), DiscordIntegrationHandler(), Perpetuum.Services.EventServices.EventProcessors

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, AccountCreate()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), LoadItemOrThrow(), PerpetuumException(), if(), Perpetuum.Items.Helpers

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items, TryGetPropertyModifier()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RedeemableItemList()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): ServerWideEpBonusRepository.cs, Get(), Save(), Perpetuum.Services.EventServices, GetForUpdate(), ServerWideEpBonusState()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), ToString(), ToDictionary(), Perpetuum.Items, randomQuantity()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): ServerWideEpBonusState.cs, ServerWideEpBonusState.cs, ServerWideEpBonusState(), IsActive(), GetRemaining(), Perpetuum.Services.EventServices

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSiteSetEffectBonus

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), CorporationVoteSetTopic, using(), Perpetuum.RequestHandlers.Corporations

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, EntityFactory(), Create(), Perpetuum.EntityFramework, if()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, if(), BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, if(), PerpetuumException(), Perpetuum.Deployers, CreateDeployableItem(), CanDeploy()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, Perpetuum.Containers, Container, GetOrThrow(), GetContainersWithItems(), return()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, IContainerAccessChecker, Create(), CheckDockedState(), switch(), Perpetuum.Containers

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, SendStateToClient(), IRelayStateService

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketInsertStats

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), SetRobotTint, Perpetuum.RequestHandlers, HandleRequest()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), Init(), ProductionComponent(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), Perpetuum.RequestHandlers, RobotEmpty, HandleRequest()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository(), GetAll(), Perpetuum.Robots.Fitting, Get()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, Update(), Delete(), if(), Insert()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), Perpetuum.Zones.Training, UseItem(), TrainingKillSwitch

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, Perpetuum.Zones, IZoneManager, ZoneManager, GetPlayer(), TryGetPlayer()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, OnPropertyChanged(), catch(), if(), foreach(), TryAdd()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDelete

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, Perpetuum.Units, Tag(), GetTagger()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), GetTargetsByPosition(), if(), FieldEccmEffectGenerator(), ApplyFieldEffect()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), if(), TryInvokeCommand(), ParseAdminCommand(), AdminCommandRouter()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedItemsHander

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToDictionary(), ToString(), Perpetuum.Groups.Corporations

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, GetCharacterSocial(), Perpetuum.Services.Social, if()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), if(), StopProcess(), ProcessManager(), foreach()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), GlobalTimer(), Perpetuum.Timers, IsPassed()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionSiteInfo

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, _converter(), DelegateConverter(), Convert(), Perpetuum.Converters

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), BuildScanResultPacket(), ScanItems(), ItemScannerModule(), Perpetuum.Zones.Scanning.Modules

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentGiveUp, HandleRequest()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), TrainingRewardRepository(), Perpetuum.Zones.Training.Reward

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, foreach(), MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxChange, using()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RobotTemplatesModule, CachedRobotTemplateReader()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem, HandleRequest(), using()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Load(), RelicsModule, if(), Perpetuum.Bootstrapper.Modules

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, using(), HandleRequest(), TrashItems, Perpetuum.RequestHandlers

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), GetRifts

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSettingsGet

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, HandleRequest(), using(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), RebuildSlots(), if(), LoadFromGenxy(), PopulatePicks()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, OnSummonSuccess(), Perpetuum.Zones.NpcSystem, NpcEgg, Initialize()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), ChangeModule()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, Perpetuum.RequestHandlers.Extensions, using(), ExtensionReset, HandleRequest()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), CorporationDocumentCreate, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), Perpetuum, if(), foreach()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Update(), TurretAI(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader(), GetArtifacts()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), ToEscortIndustrialDroneAI()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Shutdown(), Perpetuum.AdminTool

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, InverseBoolConverter, Convert(), ConvertBack()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage(), return(), TryGetValidPosition()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, DoTeleport()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), AcceptVisitor(), GetTeleportDescriptions(), Activate(), Perpetuum.Zones.Teleporting

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), IN(), LoadAsync(), for()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangInfo()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Dock, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), lock(), TradeRetractOffer()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), RemoteControlledUnit, Perpetuum.Zones.RemoteControl

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Perpetuum.Zones.PBS, PBSObjectSaver(), if(), Update()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, for(), CheckSlope(), UpdateSlope(), UpdateSlopeByArea(), SlopeLayer()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, using(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailMoveToFolder

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), DefaultSystemContainer, Create(), Perpetuum.Containers.SystemContainers

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), if()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat(), PseudoThreat()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), GetById(), CustomRiftConfigReader(), CustomRiftConfig(), Destination()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), AddProperty(), GetTargetsByPosition(), if(), FieldReactorStabilizerEffectGenerator()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), if(), CollectReprocessSession(), RealMaxSlotsPerCharacter(), Reprocessor()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), SpawnRift(), RiftManager()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), PrintDebug(), if(), GetLootItems(), IsInAssignment()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), GoodiePackRedeem(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, Perpetuum.AdminTool.Settings, if(), BuildConnectionString()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), Perpetuum.Modules, SetupEffect(), GangModule()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), Perpetuum.Units, Build(), foreach()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, SparkTeleportRepository(), PerpetuumException(), CreateFromRecord(), if(), NotImplementedException()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), ZoneClearWalls, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, CharacterList(), HandleRequest(), foreach()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, foreach(), ZoneExtensions, FindContainerOrThrow(), FindContainer(), Perpetuum.Zones

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), BaseSelect

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentCancel, HandleRequest()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, ToDictionary(), Perpetuum.EntityFramework, DefinitionConfig(), if()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteChar(), if(), for(), GenxyWriter(), WriteHexInteger()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, OnDead(), GetWinnerCorporationEid(), DestructionSAP(), if(), AppendTopScoresToPacket()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootGenerator(), RelicLootItems(), RelicLoot(), GetLootItemBuilder(), if()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), SendRobotTemplateList(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, LoadByPresenceAsync(), Perpetuum.AdminTool.Npc, FlockLoad, LoadAllAsync()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, AdminCommandData, Create(), CommandArgs()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, foreach(), CollectComponentsFromMission(), SetComponents(), if(), RandomCalibrationProgram()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), Update(), Perpetuum.Services.RiftSystem.StrongholdRifts, if(), return()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Point(), Perpetuum, Ground(), GetRandomPosition(), GetCenter()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit(), SetCredit()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Info_is_recorded(), Perpetuum.Tests.Unit, Exception_is_recorded_as_an_exception_event(), RecordingLoggerTests()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), CorporationGetDelegates, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetNote, HandleRequest()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, DateTimeOffset(), HandleRemovedCacheItem(), Clear(), Perpetuum, foreach()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo, if(), HandleRequest()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Create(), Modify(), ItemPropertyModifier(), switch(), if()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, DefaultPropertyModifierReader, GetByDefinition(), Init()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances(), GetStanding(), GetStandingForDefaultAlliances()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, MaterialInfo, ItemInfo(), Perpetuum.Zones.Terrains.Materials, ToItem()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetTerritories, foreach()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToString(), Perpetuum.Zones.Artifacts, ToDictionary(), Artifact()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnAreaUpdated(), OnUpdated(), OnUpdating(), Layer(), for()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, ToString(), DirectPresenceConfiguration(), PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Translate(), Perpetuum.AdminTool.ViewModels, CanRefresh(), RefreshAsync(), AutoMarketStatisticsViewModel()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Packet(), ErrorPacketBuilder(), Build()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), DamageProcessor(), ProcessDamage(), OnRequipUnit(), lock()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, GetDynamicTemplateDefinition(), IsDefinitionDynamic()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), LogExceptions(), Perpetuum, catch()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, Perpetuum.RequestHandlers.Channels, if(), ChannelLeave(), HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, GetExtensionHistory(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionHistory()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionHistory, if()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), PlayerMoveCheckQueue(), Dispose(), catch(), if()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), Perpetuum.Services.EventServices.EventMessages, GetMessage(), NpcMessage()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), Perpetuum.Items.Templates, ToDictionary(), OnBuild(), OnValidate()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, InactiveAI()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), CanDeploy(), if(), Perpetuum.Deployers

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterPatrolAI()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, CalculateValue(), ApplyEffectModifiers(), switch(), GetValueByPlantType(), Perpetuum.Modules.ModuleProperties

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Visit(), Perpetuum.Units.DockingBases, UndockSpawnPositionSelector

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess(), foreach(), return()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionReprocess()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AddProperty(), OnAction(), Perpetuum.Modules, OnError(), AcceptVisitor()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetRunsOnZone(), Visit_MissionStructureTarget(), Visit_MissionTarget(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), Deploy(), GateDeployer(), Perpetuum.Zones.Gates

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MassMailSend

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, using(), MissionSpotPlace, HandleRequest()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), Add(), Perpetuum.Zones.Beams, IBeamService

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), if(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationTransfer

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), Update(), ToRetreatIndustrialDroneAI()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DoExtractMinerals(), foreach(), CheckEnablerEffect(), if(), DrillerModule()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToString(), ToDictionary(), Perpetuum.Services.Social, FriendInfo()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult(), FindClosestWalkable(), Find()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ToAggressorAI(), Exit(), Perpetuum.Zones.NpcSystem.AI, ReturnToHomePosition(), Update()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), _onNext(), WeatherEventListener(), Perpetuum.Services.Weather

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, HandleRequest(), foreach(), while(), using(), Perpetuum.RequestHandlers

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSNodeInfo

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), Perpetuum.Modules.EffectModules, OnStateChanged(), CanApplyEffect(), AcceptVisitor()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), UnlockedSpark(), ToDictionary(), Perpetuum.Services.Sparks

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetAllRaceExtensions(), ExtensionReader(), GetEnablerExtensions(), GetCharacterDefaultExtensions()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentRetrieve

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, HandleRequest(), TransferData(), if(), Perpetuum.RequestHandlers

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if(), ArtifactScannerAmmo()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, Perpetuum.Zones.Terrains, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains, ITerrain

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInsuranceDelete()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), SelectActiveRobot(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), HandleRequest(), using(), Perpetuum.RequestHandlers.Production

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Clear(), Log(), Perpetuum.Tests.Fakes, lock()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefine(), using()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), if(), IsHostile(), Kill(), IndustrialTurret()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, GangCreate()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, MarketAveragePriceEntry(), LoadAveragePrice(), Perpetuum.Services.MarketEngine, if()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using(), RemoveMissionStructure

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, Perpetuum.Services.Sparks, foreach(), GetAllBySparkID(), SparkExtensionsReader

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteDelete, HandleRequest(), using()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), if(), YellowPagesSubmit()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), return(), ToEnumerable(), Perpetuum.Data

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), if(), MaxLockedTargetsProperty()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), Perpetuum.RequestHandlers.Corporations, CorporationCreate(), HandleRequest()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert(), ConvertBack()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), StackSelection

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, ZoneCopyGroundType(), HandleRequest(), for()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper(), foreach(), GetStrongholdTargets()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, Perpetuum.RequestHandlers.Characters, HandleRequest(), foreach()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), PerpetuumException(), CanUse(), switch(), GenxyException()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionCPRGForge()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), catch(), OnPBSStartFacility(), using()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, IArtifactRepository, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), foreach(), Perpetuum.Robots, if()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, if(), Perpetuum.RequestHandlers.Missions, MissionResolveTest(), HandleRequest()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), Perpetuum.Zones.Terrains, IsPassable(), Build(), Generate()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Build(), ToDictionary(), Perpetuum.Items.Templates, Create(), Validate()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, using(), HandleRequest(), MassMailOpen, Perpetuum.RequestHandlers.Mails

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, if(), HandleRequest(), MailUsedFolders

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationHangarListAll()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), UpdateNews, HandleRequest(), Perpetuum.RequestHandlers

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEvent, Builder(), TransactionLogEventBuilder()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), return(), InitMedicine(), WallHealerDeployer(), if()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), CorporationDocumentDelete, if(), Perpetuum.RequestHandlers.Corporations

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), TrackedMail, toDictionary(), Perpetuum.Services.Mail

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, RemoveFromContainer(), ToDictionary(), CreateTargetItem(), CheckGlobalLimit(), Perpetuum.Services.ItemShop

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), PBSActiveObjectAction(), PBSActiveObject(), OnUpdate(), Perpetuum.Zones.PBS

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), HandleRequest(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), Perpetuum.RequestHandlers, SignOut, using()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), return(), SaveToDb(), if(), foreach()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, CheckConsistency(), ToString(), PlantRule(), GetBlockingHeight(), return()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint, SendSafeSpawnPoints()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), ForceStanding(), using(), Perpetuum.RequestHandlers.Standings

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, if()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production, using()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, using(), ZoneSampleDecorEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), ZoneSOS()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Perpetuum.RequestHandlers.Zone, Visit(), UseItemVisitor(), if()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), LazyLookup(), Contains(), Perpetuum.Collections

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), using(), HandleRequest()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Enter()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, HandleMessage(), GetEffect(), TryGetWeatherMessage(), TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), OnOrderTypeFilterChanged(), foreach(), if(), CanRefresh()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), if(), SendToAll(), GetMember(), Channel()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), DoRefresh(), ArtifactRefresher, Perpetuum.Services

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, LoggerCache(), LoggersModule, Load(), ChannelLogger(), Perpetuum.Bootstrapper.Modules

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, WithDefinition(), SetID(), Build(), FlockConfigurationBuilder(), With()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), WreckBeamBuilder(), GetWreckBeamType(), Perpetuum.Units

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, AddNews

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, GetHashCode(), Node()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarFolderSectionDelete()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarLogClear, HandleRequest()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDeleteApplication

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, if(), HandleRequest(), MissionGetOptions(), Perpetuum.RequestHandlers.Missions

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetAltitude(), Perpetuum.Zones.Terrains, IAltitudeLayer, GetValue()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), TileScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, AddSetMemberViewModel(), foreach(), OnFilterTextChanged(), MatchesFilter()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), CharacterIsOnline(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), ModuloBasedSelector(), Perpetuum.Selectors

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionReloadCache()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), ToDictionary(), Perpetuum.Services.TechTree

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), RelayOpen(), Perpetuum.RequestHandlers

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), BufferedLogger(), Perpetuum.Log.Loggers, Log()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, CorporationApply(), HandleRequest()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, IPBSEventHandler, HandlePBSEvent(), Perpetuum.Zones.PBS

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfoFlushCache

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinNewEntries()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnTargetScanned(), OnAction(), if()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, EpForActivityLogger, BuildCommand()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), WeightedCollection, Add()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), ProductionDataAccess(), foreach(), GetDecalibration()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, Perpetuum.RequestHandlers.Mails, MailSend, HandleRequest()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityInfo()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfo

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), if(), Perpetuum.Modules

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), PBSEgg(), if(), DoSummon()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), foreach(), DrawAllTargetsOnZone(), DrawEntriesOnBitmap()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory, HandleRequest()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, ToString(), SpawnPortalMessage()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), LoadChassisBonusesAsync(), if(), Perpetuum.AdminTool.NewRobot

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), if(), foreach()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSetInsurance

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeGetRegistrationInfo()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), ProductionPrototypeQuery(), Perpetuum.RequestHandlers.Production

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ToString(), ProductionRefreshInfo

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Perpetuum.Zones.Terrains, Factory(), Update()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onRollback(), _onCompleted()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, EnqueueAccount(), ILoginQueueService, Perpetuum.Services.Relay

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), Factory(), if(), Perpetuum.Services.ProductionEngine

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, PBSEventArgs(), NodeAttackedEventArgs()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GetNonPersistentArtifactIds(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), if(), MiningLogHandler(), foreach()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), TryAdd(), OnPropertyChanged(), catch()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), BeamPacketBuilder(), Perpetuum.Zones.Beams

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeDeleteChanges(), ComputeChanges()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), Perpetuum.AdminTool.Entities, if(), BuildRoots()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo(), AddThreat(), return()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, LoadAccount(), SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnAction(), if(), OnRepair()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), Perpetuum, if(), GetHashCode()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, Upsert(), IDiscordPinStateRepository

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, CheckAccess(), if(), Visit(), ContainerAccessChecker()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), AutoActivatedTypesModule

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), IDynamicProperty, Perpetuum.EntityFramework

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), Exit(), ToInactiveAI(), WriteLog()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, HandleRequest(), NewsCategory()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), if(), catch()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, PunchBag, ToDictionary()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, ContainsOrEquals(), ParentOf(), CategoryFlagsNode

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Update(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, IsPresenceInSpawningState(), GetSpawnPosition(), Update()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetHighScores()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), Clear(), if(), Perpetuum.EntityFramework

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), ServerShutDownState(), Perpetuum.RequestHandlers

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, Format(), ILogEventFormatter

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), Perpetuum.Zones.Training.Reward, ITrainingRewardRepository

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), MissionsModule, Perpetuum.Bootstrapper.Modules

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoSet(), HandleRequest()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, HandleRequest(), ZoneCreateIsland, Perpetuum.RequestHandlers.Zone

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), RequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), using()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetMyInfo

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, GetDictionary(), ICustomDictionary, catch(), Perpetuum

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, ProximityProbeList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), EpForActivityLogEvent(), Perpetuum.Accounting

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AddProperty(), GeoScannerAmmo(), CalculateValue()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, ToDictionary(), AccountTransactionLogEvent()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), ProductionResearchQuery(), Perpetuum.RequestHandlers.Production

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, IConvertible, Perpetuum.Converters, ConvertTo()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit, OnUpdate()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, Perpetuum, LoggerCache()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, InfoProperty(), CalculateValue()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, Perpetuum.RequestHandlers, HandleRequest()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, Perpetuum.Accounting, BuildCommand()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), IInterzonePresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), AccountCreditHandler(), if(), ProcessCreditPayments()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, CorporationMember, ToDictionary()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentList

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, ToSql(), IPendingChange

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), TestOne(), Perpetuum.Services.MissionEngine, catch()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), CreateDeployableItem(), Perpetuum.Zones.PBS

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, switch(), Perpetuum.Log.Formatters, Format(), DefaultLogEventFormatter

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, foreach(), GetArtifacts(), switch(), Perpetuum.Zones.Artifacts.Repositories

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEffects()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), MissionArtifactReader()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Exit(), Update(), Enter()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCount()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, TotalOut(), OnPropertyChanged(), OnIsLoadingChanged(), foreach()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, InsurancePrice, ToDictionary(), Perpetuum.Services.Insurance

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, if(), Perpetuum.Units

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, EffectInfo(), ToDictionary()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Perpetuum.Modules, GetModifiers(), if(), Init()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorDamageProperty()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetBannedMembers()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), MineralExtractor(), if(), MineralDistance()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, foreach()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), Perpetuum.Modules, SiegeHackModule()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates, EntityAttributeFlags()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed(), if()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, if(), CreateBeams(), CreateBeam(), CreateDebugBeam()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, IMessage, ToBytes(), Perpetuum

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers, DecorCategoryList

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneServerMessage

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, ChannelRemoveBan(), HandleRequest()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentConfig()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmo(), MiningAmmoModifier(), if(), MiningCycleTimeModifierProperty()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, SystemInfo, Perpetuum.RequestHandlers, HandleRequest()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, SparkTeleportList(), HandleRequest()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocessQuery()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, DeselectCharacter(), HasFreeSlot()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), Perpetuum.Robots.Fitting, IFittingPresetRepository

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest(), using()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultCorporations()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxLogList

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetContainer(), SetItem(), SetInvolvedCorporation()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), OnUnitTileChanged(), if(), SelectOptimalLockIndustrialTargetFor()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMoveUnit()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, ZoneSetQueueLength, HandleRequest()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, using(), PerpetuumException(), HandleRequest()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, AlarmStart

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, ChannelTypesModule

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Markets

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), MineralScanResultList, Perpetuum.RequestHandlers

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForgeQuery()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), if(), Perpetuum.AdminTool.Packages

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Contains(), Diagonal()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, LoadFromClone(), RobotTemplateRelationData()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), foreach(), if(), ItemSupply()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, _onSubscribe(), AnonymousObservable()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, IGameTimeService, GetCurrentDayTime()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, HighScore(), Perpetuum.Services.HighScores, ToDictionary()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), HighScore(), if(), CreateHighScoreFromRecord()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, Perpetuum.RequestHandlers.Mails, MailList, HandleRequest()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelJoin()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, ChannelList(), HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, The_cache_reload_runs_outside_any_transaction(), Both_statements_run_and_in_order(), The_recalculation_runs_inside_a_transaction()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, return(), ToInsertString()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), CorporationApplication(), GetAllByCorporation(), ToDictionary()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), ConvertTilesToList(), Perpetuum.Zones.Environments, LoadEnvironmentSql()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, StandingLogEntry, ToDictionary()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), Get(), Perpetuum.Services.Sessions, ISessionManager

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, AddToDictionary(), TransferToConnections(), ICorePumpHandler

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo, HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, CorporationHangarRentPrice, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect(), AcceptVisitor()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), DeleteById(), Get(), GetAll()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldEccmEffectGeneratorDeployer()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), CollectEnvironmentFromPosition(), if(), for()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), Behavior(), NeutralBehavior()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SendProgressToPlayer(), if(), SpecimenProcessingSAP(), SiegeItem()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, Perpetuum.RequestHandlers, HandleRequest()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), if(), Perpetuum.Services.Sessions

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap(), DisplaySpots()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportQueryWorldChannels

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, Perpetuum.Zones.Effects, OnRemoved()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, SendStateToClient(), Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary(), ISmartCreatureGroup

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), GetNextID(), Perpetuum.IDGenerators

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, ProductionServerInfo(), HandleRequest()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), foreach(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, if(), GetEnumerator(), foreach(), NotOfTypeHolder()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), IEntityVisitor, Perpetuum.EntityFramework

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, GetTargets(), Perpetuum.Zones.Effects

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders(), HandleRequest()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), Perpetuum.Zones.PBS, OnAction(), if()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), HandleRequest_old(), using()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterCorrectNick()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, foreach(), GetJoinChannelData()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetZoneInfo

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Create(), OnValidate(), Perpetuum.Items.Templates

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, using(), Post(), Perpetuum.Network

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), HandleRequest()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, CorporationListMyApplications, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), Perpetuum.RequestHandlers, FreshNewsCount

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), foreach(), AddRobotTemplateMergeAsync(), AddChassisBonusAsync()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, for(), if(), OnUpdating(), Perpetuum.Zones.Terrains

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach(), CountPlants()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, GetLineOfSight(), Perpetuum.Units

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList, HandleRequest()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountList()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters(), HandleRequest()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAvailablePoints()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), IsHostile(), LockHostile(), if()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Log(), ConsoleLogger(), Perpetuum.Log.Loggers

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), GetWithItems(), GetFromStructure(), if()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), if(), Perpetuum.Host, Update()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, Perpetuum.Services.PathFind, EnqueuePathFinding(), IPathFindService

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, ExtensionPoints, GetNominalExtensionPoints()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, Perpetuum.Services.PathFind, PathFindInfo(), HomePathFindInfo()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnDispose(), Create(), OnCompleted(), OnNext()

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, ContainsZone(), foreach(), GetZone(), if()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), GiveExtensionPointsToAccounts(), InformAffectedCharacters(), if()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), UpdatePoints(), Perpetuum.Services.TechTree, GetAvailablePoints()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, Update(), getWeatherState(), CreateUpdatePacket()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), Perpetuum.Units, UnitUpdatePacketBuilder()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ItemTradeInfoBuilder, ToDictionary(), Perpetuum.Services.Trading

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), LockingTimeProperty()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetQueueInfo

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService, Update()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), Perpetuum.Log.Loggers, NullLogger

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), Perpetuum.Services.ProductionEngine, NextRoundProduction()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), _characterFactory(), CreateNewCharacter(), Perpetuum.RequestHandlers.Characters

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), ZonePBSTest, Perpetuum.RequestHandlers.Zone

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), if(), MissileWeaponModule(), ExplosionRadiusProperty()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), ToString(), Perpetuum.Zones.Intrusion

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), SendVolunteerStatusToMembers(), GetExpiredVolunteers(), VolunteerCEOService()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, if(), ReturnToHomePosition(), WriteLog(), AttackCombatDroneAI()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, Update(), IRiftManager

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, GetAll(), if(), PerpetuumException(), VolunteerCEORepository()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Reset(), if(), Perpetuum.Timers, Update()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadAllPackagesAsync(), Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadSeasonUsageAsync()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), Perpetuum.AdminTool.Views, OnAddItemClick()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, if(), RequiresGameRootFactAttribute()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), Perpetuum.Units.UnitProperties, OnAfterPropertyChanging()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneRemoveObject()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, if(), foreach(), StartRetreatPath(), FleeAI()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, SparkExtension, ToDictionary()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, foreach(), NotifyClient(), if(), SetPauseInFacility()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, MassMailNewCount, HandleRequest()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, Perpetuum.Services.ProductionEngine, ProductionDecalibration(), DistortionMultiplier()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), LazyDictionary(), Remove(), GetEnumerator()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), IRandomFlockSelector

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), return(), BuildConstructionAmmoLoot(), GetByLevel()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), EffectModule(), OnApplyingEffect(), SetupEffect()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), TechTreeGroupInfo, Perpetuum.Services.TechTree

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), CleanExpiredThreats(), lock(), foreach()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), if(), IsEnoughCapacity(), ToDictionary()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetResearchLevel(), if(), foreach(), GetCalibrationDefault()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), if(), EconomyRepository(), using()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, LongIDGenerator

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), VisitLock(), Perpetuum.Zones.Locking, BuildPacket()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), return(), if()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, foreach(), if(), WriteHarvestLogToSql(), HarvestLogHandler()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, switch(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, Perpetuum.RequestHandlers.Production, ProductionCPRGInfo(), HandleRequest()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff(), HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailList

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, using(), foreach(), HandleRequest()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), Perpetuum.Zones

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), if(), foreach(), Trade()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), MailEventReport(), if(), SendWelcomeMail()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), Perpetuum.Robots.EquipmentSets, GetThresholds(), GetSetIdsForDefinition()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Perpetuum.RequestHandlers.Extensions, Extension(), HandleRequest()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, if(), DoSelectNpcsFromPool(), CreateAndAddFlock(), DoStrictDefinitionFlocks()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), ItemResearchLevel, Perpetuum.Services.ProductionEngine

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), catch(), FreeRoamingPathFinder(), Node()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), NotImplementedException(), GetNextPresence(), for()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, ProxyBuilder(), Build()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, return(), if()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, IBuilder, Build()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEntityChangeState

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), EntityEnvironmentDescription, Perpetuum.Zones.Environments

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), foreach(), Start(), Perpetuum.Zones.Movements

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, ConnectionActivity(), IsSilentForLongerThan(), Touch(), Perpetuum.Network

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), PropertyOnPropertyChanged(), Perpetuum.Units

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, CreateAndConfigureRcu(), if()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Perpetuum.Tests.Fakes.Sessions, Contains(), Add(), Get()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountGetTransactionHistory()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetLayerByType(), Terrain, GetMaterialLayer(), Perpetuum.Zones.Terrains

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), RawSqlChange(), Perpetuum.AdminTool.NewRobot, StripPartRefKeys()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, Perpetuum.RequestHandlers, HandleRequest(), GoodiePackList()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), SetStatus(), if(), catch()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, Get(), GetAccessLevel(), Delete(), GetAll()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, Perpetuum.Modules, SetupEffect(), if(), CreateAndConfigureRcu()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, GetByPresence()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnBuild(), ItemTemplate(), if(), OnValidate()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), ISparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessReceivedRawData(), for(), OnProcessOutputPacketData()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitReader

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules.RemoteControl, SetupEffect()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetPlantsMode

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), foreach(), DrawRamp(), for()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, using(), if(), NewItemRepository(), while()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, OnBuild(), if(), foreach()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, ILogger, Perpetuum.Log, Log()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), SetWithAbsoluteExpiration(), if(), Set()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, Cell(), ToString()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), foreach(), GenerateHeat(), OnGathererMaterial()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), TryGetPlayer()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Perpetuum.Zones.Scanning.Results, foreach(), Build()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.40
Nodes (5): Effect.cs, if(), OnRemoved(), foreach(), Effect()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, GetCommandByText(), Commands()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Get(), Perpetuum.Services.Sparks, CreateSparkFromRecord(), foreach()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), catch(), OnIsLoadingChanged()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), CombatDrone(), IsCommandBotPrimaryLock(), IsHostile()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGlobalAveragePrices()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), GetResearchLevels(), Perpetuum.RequestHandlers.Production

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Build(), Robot, GetOrThrow()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, Check(), IArgument

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), GetUnitInfo(), Perpetuum.Zones.CombatLogs

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), Perpetuum, IFinder

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ExecuteAsync(), ChangeApplier()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), Perpetuum.Bootstrapper.Modules, SeasonModule

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, HandleRequest(), UseItem, Perpetuum.RequestHandlers.Zone

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionQueryLineNextRound()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), AllianceDescription, Perpetuum.Groups.Alliances

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, ZoneCreateGarder, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEnvironmentDescriptionList

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), if(), Perpetuum

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, Perpetuum.Services.MissionEngine.MissionTargets, MissionEventInfo(), IsDefinitionMatching()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, Dispose(), PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), OnAction(), AddProperty(), Perpetuum.Modules

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, OnPropertyChanging(), CalculateValue(), CalculateArmorByPercentage()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), ZoneSelfDestruct(), Perpetuum.RequestHandlers

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), AmmoProperty(), Perpetuum.Items.Ammos

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, if(), NormalRoamingPathFinder(), return(), Node()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, ICombatLogSaver, Save(), Perpetuum.Zones.CombatLogs

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, GetAllByAccount(), Perpetuum.Accounting.Characters, ICharacterProfileRepository

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), Perpetuum.Accounting, GetByAccountTransactionType()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, ICharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, SentryTurret(), if(), IsHostile()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), Update(), TimedProcess()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Find(), while(), Perpetuum.Zones.Finders.PositionFinders

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), AppendTo(), LockPacketBuilder()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneFixPBS

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, if(), for(), SetGroundTypeWithCircle()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), return(), if()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), if(), PerpetuumException()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), IsOnline(), GetByCharacter()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), Perpetuum.Zones.Locking, VisitUnitLock()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), PerpetuumException(), CharacterSelect()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), if(), ExtensionRemoveLevel()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), ContainerFinder(), Visit()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, if(), PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), SensorDampenerModule(), AddProperty()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), if(), PickAttributeLeg_Click()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitLayer(), VisitMineralLayer()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), ConvertFromString(), if()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), foreach(), if()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), ForceGrowWall(), if()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), MobileStrongholdTeleport(), CheckDeploymentAndThrow()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), OnDebugLOS(), IsInLineOfSight()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), if(), GetAll()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, SetupEffect(), CreateAndConfigureRcu(), Perpetuum.Modules

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), catch(), if()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, if(), EnvironmentalEffectHandler(), OnStateChange()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), OnChanged(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel(), Perpetuum.Services.Channels

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), CharacterSocial(), if()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), Hostile(), if()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), CalculateBarrier(), TerraformableAltitude()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), foreach(), RefreshDerivedAsync()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), EnlistVolatile(), action()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), Perpetuum.Tests.Integration.Infrastructure, catch()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition(), IsPresenceInSpawningState()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange(), OnSpawned()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog(), SaveToDb()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, if(), foreach()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, RandomIDGenerator, Fix()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): Wallet.cs, if(), OnBalanceUpdating(), SetBalance()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), Multiply(), ToHumanTimeString()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), if(), CreateNewSteamAccount()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetOnline

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), RandomMission(), CheckForBrokenLinks()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), if(), QuadTree()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), ReprocessSessionMember(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, foreach(), AppendPartStats(), if()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), if(), CheckDeploymentAndThrow()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), if(), SendMessageToAll()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), SpawnRift(), StrongholdRiftManager()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, Decompress(), fixed()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), Equals(), if()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Perpetuum.Items, Dispose()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), RebuildAmmoPicks(), foreach()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), IntRange(), ToString()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), if(), NpcStateAnnouncer()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), Equals(), if()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), DynamicProperty(), OnPropertyChanged()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), GetGangMembers(), SendPacketToGang()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, Perpetuum.Robots, RobotHead()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): ServerWideEpBonusRepository.cs, Read(), ClearExpired(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), OnPickAttributeClick(), if()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), HarvestingAmountModifierProperty(), AddEffectModifier()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), ItemPropertyModifier(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), foreach(), MissionFilter()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageUsageRow(), PackageRepository()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence(), InitStateMachine()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), Flush(), OnFlushing()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), StationaryCombatAI(), FindHostiles()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, Enter()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, IRobotTemplateReader, Perpetuum.Items.Templates

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), OnValidate(), RobotInventoryTemplate()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), ToAttackCombatDroneAI(), if()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, CorporationDescription, ToDictionary()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), GetRobotInfo(), if()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), if(), BuildInsert()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), new(), EXISTS()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Update(), SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, MissionStructureNameGenerator, Generate(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), Equals(), TimeRange()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), ToAggressorAI(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), if(), foreach()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Perpetuum.Comparers, Equals()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), while(), NewRobotRepository()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetInfo

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Info(), Warning()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), Perpetuum.Players, while()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), if(), TranslationStore()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), OnApplyingEffect(), SensorBoosterModule()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), AddItemTradeInfo(), Visit()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), if(), foreach()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), catch(), OnIsLoadingChanged()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), OnPropertyChanged(), RefreshAvailableMaterials()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), SetupEffect(), if()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), ModuleTemplate(), if()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), foreach(), if()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), PerpetuumException(), if()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Perpetuum.Zones.Movements, Start()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), if(), Select()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), AcceptVisitor(), Perpetuum.Zones.RemoteControl

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), while(), for()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), SensorJammerEventArgs(), if()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, Build(), foreach()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), OnError(), WebberModule()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), SilentFor(), if()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner(), if()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, RebuildAvailableFields(), foreach(), if()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CreateDeployableItem(), CanDeploy()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, Perpetuum.Units, NullCoreRecharger

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), if(), for()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, Equals(), RemoteChannelEventHandler()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, SelfDestructModule(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, GroundType.cs, GroundType.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, RobotInfoPacketBuilder(), AppendRobotProperties()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum, ErrorCodes.cs, ErrorCodes.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, Perpetuum.Zones.CombatLogs, CombatEventHandler.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2454 - "Entity (Community 2454)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2570 - "File (Community 2570)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, SeasonScoringMode.cs, Perpetuum.Services.Seasons

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), AddProperty()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, Perpetuum.Collections.Spatial, GridDistricts.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, AddProperty(), SupportRemoteControllerModule()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, if(), RoamingFlock()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, if(), SentryTurretRetreatAI()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, Perpetuum.Common, GenxyVersion.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, EntityDbState.cs, Perpetuum.EntityFramework

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, Perpetuum.Zones.PBS, PBSEnergyState.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, PBSLogType.cs, Perpetuum.Zones.PBS

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, MovePlayer(), if()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): LockState.cs, Perpetuum.Zones.Locking, LockState.cs

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, if(), MarketCreateBuyOrder()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, Perpetuum.Services.Channels, PresetChannelRoles.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, PresetCorporationRoles.cs, Perpetuum.Groups.Corporations

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): SocialState.cs, Perpetuum.Services.Social, SocialState.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, EncryptedTcpConnection(), ProcessData()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2723 - "Entity (Community 2723)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

