# Graph Report - src  (2026-08-17)

## Summary
- 20804 nodes · 35125 edges · 2744 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `SeasonRepository` - 3 edges
2. `ChangeAmmo` - 3 edges
3. `UnpackItems` - 3 edges
4. `EquipmentSetRepository` - 3 edges
5. `ILootItemRepository` - 3 edges
6. `ListContainer` - 3 edges
7. `TrashItems` - 3 edges
8. `IWeatherService` - 3 edges
9. `PackItems` - 3 edges
10. `RelocateItems` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, UnlockAllEP(), Unknown(), SetMaxSessions(), Secure(), SaveLayers(), RenameCorp(), EPBonusSet() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, UnitEventHandler(), UnitEnterPacketBuilder(), WriteRobotComponent(), Visit(), WriteModule(), AddProperty() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteSuccessLogAllTargets(), while(), WriteAllTargetsToSql(), TryAdvanceTargetGroup(), ToDictionary(), ToString(), SpawnRewardItems() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckNickAndThrowIfFailed(), CheckNextAvailableUndockTimeAndThrowIfFailed(), IsPrivilegedTransactionsAllowed(), IsFriend(), IsInTraining(), TransferCredit(), TechTreeNodeUnlocked() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, CamouflageBonus(), CalculateTokensDrop(), ApplyTeleportSicknessEffect(), AcceptVisitor(), ApplyInvulnerableEffect(), CheckDockingConditionsAndThrow(), catch() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, HarvestPlantRandomTarget(), GetLevelMultiplier(), GenerateResearchResultAsSecondaryDefinition(), foreach(), FindArtifactRandomTarget(), FetchItemRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteRoleHistory(), WriteValueToDb(), WriteRenameHistory(), WriteMemberHistory(), ToDictionary(), SetPublicProfile() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, OnTakeLoots(), OnRemovedFromZone(), OnCanApplyDespawnEffect(), OnUpdate(), Looters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ToDictionary(), SwitchEventInfo(), SummonEggEventInfo(), SubmitItemZoneTarget(), SpawnNpcOnSuccess(), SendReportToMissionEngine() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, while(), switch(), ReadLongArray(), ReadKey(), ReadLong(), Read() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, NotImplementedException(), LogEpForActivity(), LogTransaction(), GetDailyPointsSum(), GetBoostedExtensionPoints(), GetBoostMultiplier() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandlePutLoot(), HandleModuleUseByCategoryFlags(), HandlePing(), TerrainUpdateNotifier(), switch(), HandleSetLayer(), HandleReleaseLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, Perpetuum.Services.MissionEngine.MissionTargets, MassproduceRandomTarget(), UseSwitchRandomTarget(), UseSwitchMissionTarget(), SubmitItemRandomTarget(), SubmitItemMissionTarget() (+37 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PBSRepairFacility(), PBSRefineryFacility(), CancelProduction(), CalculateResultingPoints(), PBSPrototyperFacility(), PBSMillFacility() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, OnPBSEggDeployed(), LoadConnectionsFromSql(), PBSFlattenTerrain(), PBSConnection(), OnPBSObjectDeployed(), GetLootFromCapsule(), GetFullLootFromBase() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, CleanUpCharacterLeave(), catch(), AddInvite(), AddLeaveEntry(), Perpetuum.Groups.Corporations, IsStandingMatch() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, GetLevelMultiplier(), GetCombinedDefinitionFromPools(), GetArtifactFromPool(), GetRandomNpcAmountByLevel(), GetPossibleStructureTargets(), GetPossibleMissionSpots(), SelectRandomMissionStructure() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, select(), return(), ScaleComponentsAmount(), LineQuery(), IsUpdateRunning(), GetFacilityByBaseAndType(), GetFacilitiesByEid() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, CheckIntrusionStartTime(), AcceptVisitor(), ApplyEffect(), AppendSiteInfoToPacket(), OnSAPTakeOver(), OnEffectChanged(), OnEnterZone() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, PrepareInfoDictionary(), Perpetuum.Services.MissionEngine.MissionTargets, IsBranchNeeded(), SetSuccessInfo(), ToDictionary(), SuccessLogInfo, GetRewardFee() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, PBSReinforceHandler(), Perpetuum.Zones.PBS, ReinforceStateBase(), WriteLog(), NullReinforceHandler, ModifyReinforceEnd() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, catch(), CacheMissionData(), ListMissionTypes(), LookUpGrindAmount(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, GetRequiredExtensions(), GetPeriodicMissionIds() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_reach_position(), Visit_MissionTarget_research(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_rnd_point(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_lock_unit() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, ToDictionary(), Visit(), CreateWithRandomEID(), ClearVendorItems(), CreateBuyOrder(), CreateSellOrder(), FulfillSellOrderInstantly() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, return(), PBSDockingBase(), Perpetuum.Zones.PBS.DockingBases, OnUpdateToDb(), SetDeconstructionRight(), Save() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, GetHashCode(), GetPositionTowards2D(), GetTwentyFourNeighbours(), IsNeighbouring2DInt(), IsEqual2D(), IsInRangeOf3D(), Abs() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, InitState(), IdleState(), IModuleState, if(), Enter(), CreateFromCurrentAmmo() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, GetFinalReward(), for(), foreach(), DisplayComponents(), WriteParticipant(), TrySnapToPeviousMissionStructureTarget(), WriteFailure() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, EmptyRobot(), FullArmorRepair(), FindModuleByCategoryFlag(), UseItem(), UpdateVisibilityOf(), ToDictionary(), AcceptVisitor() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, ISession, if(), HandleRequest(), HandleRsaPacket(), SessionConnection(), SendMessage() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, if(), GetInConnectionsMax(), GetOutConnectionsMax(), WriteLog(), AttachConnection(), DebugInfo() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Close(), IsDBNull(), NextResult(), IndexOutOfRangeException(), GetDouble(), GetDateTime() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, FilterWork(), DeleteByStrucureEid(), Filter(), CreateTargetInProgress(), SetPositionComponents(), ResolveLocation(), ResolveLinks() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, SendDrawFunctionFinished(), return(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendBitmapFinished(), CreateBlockingMap(), CreateControlFlagMap(), CreateControlMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, NotifyOnlinePlayersSeasonStarted(), foreach(), if(), SendIntroMail(), SendFinalStandingsMail(), SelectDailyPool() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimePoints(), GetTimeMultiplier(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage(), ToString(), ToDictionary(), SetRunningProductionId() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, AcceptVisitor(), IsInAggroRange(), HasFriendsNeedingSupport(), IsFriendly(), HelpingFor(), Perpetuum.Zones.NpcSystem, OnUnitLockStateChanged() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, TryMarkIntroMailSent(), SetSeasonActive(), AddActivityRate(), AddLeaderboardReward(), AddObjective(), CreateSeason(), AddTier() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, RandomRiftPortal(), Perpetuum.Services.RiftSystem, PerpetuumException(), AcceptVisitor(), IDespawningPortal, IConfigurablePortal (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateProductionPrice(), CalculateFinalTimeMultiplier(), CalculateFinalProductionTimeSeconds(), GetAdditiveComponentForMaterial(), DeleteLine(), EndProduction(), using() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, AddCentralBank(), AcceptVisitor(), DockingBase(), CreateStarterRobotForCharacter(), catch(), DockIn() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendUInt64Array(), AppendPoint(), AppendStream(), AppendPosition(), ReadPosition(), ReadInt(), ReadLong() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InformPlayersOnZone(), InformAllPlayers(), if(), foreach(), InsertProductionLog(), Outpost(), OnIntrusionSiteInfoUpdated() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ProductionFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnLoadFromDb(), SendFacilityInfo(), RemoveStorage(), ReturnReservedItems(), ToString() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, AcceptVisitor(), OnConnectionDeleted(), OnOnlineStatusChanged(), OnEnterZone(), Perpetuum.Zones.PBS.ProductionNodes, PBSProductionFacilityNode() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, foreach(), AddLock(), CancelLock(), GetLockByUnit(), GetLockByPositionString(), GetLockByPosition() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, SubmitItemMissionTarget(), SummonNpcEggMissionTarget(), SpawnItemMissionTarget(), UseSwitchMissionTarget(), UseItemsupplyMissionTarget(), ScanUnitMissionTarget() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, UpdatePrice(), Update(), Perpetuum.Services.MarketEngine, NotImplementedException(), UpdateQuantity(), values() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, Perpetuum.Services.MissionEngine.TransportAssignments, GetRunningTransportAssignmentWrapperEids(), GetTransportStorageEid(), ManualDeliverTransportAssignment(), GetCountInfo(), GetAverageTimeInPast20Days(), GetByContainer() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, dictionaryBuilder(), catch(), AdvanceBonusInGang(), AddToFinishedMissions(), not(), MissionTargetAdvancedSingle() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, WriteFQLog(), WriteLocalChatLog(), WritePacketLog(), SendPacket(), SendCancelLogoutPacket(), SendBeam(), Update() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, if(), ICoreAcceptHandler, GetReinforceDetails(), GetBandwidthUsage(), TryCollectCoreConsumption(), SetReinforceOffset() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, AddRecruitedMember(), IsMember(), GetVoteEntries(), GetVotes(), foreach(), catch(), Create() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, ICharactersRegistered, HasAccess(), GetThis(), GetProximityCheckInterval(), GetProximityBoard(), GetDespawnHelper(), GetProbeRegistrationInfo() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Character.cs, GetCurrentDockingBase(), GetCacheKey(), GetCorporation(), CharacterFactory(), Character(), GetExtensionsBonusSummary(), GetExtensionBonusWithPrerequiredExtensions() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetMyDocumentsToDictionary(), GetDocumentConfig(), GetMyCorporationDocuments(), GetViewerByDocumentId(), GetRegisteredCharactersFromDocument(), GetSingleDocumentFromSql() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, GetUnit(), LoadUnits(), GetSessionByCharacter(), OnUnitDead(), OnGangMemberRemoved(), OnSessionStopped(), ProcessUpdatedUnits() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, Talk(), SetPassword(), SetTopic(), OnSessionAdded(), KickOrBan(), LeaveAllChannels(), GetBannedCharacters() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, CountEntries(), BulletinExists(), BulletinHandler, foreach(), DeleteBulletin(), DeleteEntry() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetTimeExtensionBonus(), GetSlotExtensionBonus(), GetMaterialExtensionBonus(), Prototyper, PerpetuumException(), Perpetuum.Services.ProductionEngine.Facilities (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Container.cs, ToDictionary(), SetLogging(), SetItemName(), AddChild(), AcceptVisitor(), CheckAccess(), SelectDamagedItems() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertColor(), ConvertByteArray(), ConvertArea(), ConvertDictionary(), ConvertDecimal(), ConvertDecimalArray(), ConvertLongArray() (+18 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SAP.cs, OnUpdate(), IntrusionCorporationScore(), IsHostileFor(), IncrementScore(), AppendPlayerTopScoresToPacket(), AcceptVisitor(), AddToZone() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, GetHashCode(), Equals(), CommunicateDeath(), CommunicateAggression(), SendMessage(), PublishMessage() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, Next(), Back(), BuildSeasonScript(), Finish(), SeasonWizardViewModel(), RemoveLeaderboardRow(), RemoveObjectiveRow() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnLoadFromDb(), OnDeleteFromDb(), OnDynamicPropertiesUpdated(), OnInsertToDb(), RemoveChild(), RebuildTree(), Perpetuum.EntityFramework (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, ProcessMyQuantity(), Log(), PerpetuumException(), LookUpSecondaryDefinition(), TryCopyQuantityFromSecondaryLink(), SetTargetPosition_RandomTarget(), TryCopyDefinitionFromPrimaryLinkedTarget() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, PerpetuumException(), Perpetuum.Services.ProductionEngine, LoadReservedItems(), GetByCorporation(), CreateProductionInProgressFromRecord(), Factory(), GetByCharacter() (+17 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfType_rejects_the_named_type_and_passes_anything_else(), ThrowIfNullOrEmpty_rejects_null_and_empty(), ThrowIfTrue_and_ThrowIfFalse_are_mirror_images(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfNotNull_invokes_the_exception_action_before_throwing() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, RunningMissionList(), PerpetuumException(), ResetMissionInProgressCollector(), RemoveMissionInProgress(), Update(), TryCreateMission(), StartMission() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, using(), Stop(), Update(), switch(), ProcessPlants(), PopulateZone() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, IsValidAttackPosition(), RunModules(), Update(), SetPrimaryDwellTime() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnInsertToDb(), OnConnectionDeleted(), OnDead(), OnEnterZone(), ToDictionary(), SetOnlineStatus() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, OnIsExportingChanged(), Deactivate(), LoadAsync(), ExportAsync(), SeasonDetailViewModel(), return(), RemoveTier() (+16 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, ChangeModuleOrThrow(), CheckUniqueModule(), EquipModuleOrThrow(), CanEquipModule(), UpdateAllProperties(), ToDictionary(), UpdateRelatedProperties() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, MakeASnapshot(), InitPoints(), IsAnySpotWithin(), IsKeepDistance(), DrawEllipseOnPoint(), CheckConditionsAroundPosition() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, DoSpawning(), CheckElapsed(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, SetSpawnDelay(), RunTask(), OnSpawned() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, Perpetuum.Groups.Corporations, IVoteHandler, InsertVote(), if(), GetVotesByGroup(), GetMyOpenVotes() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, while(), SubmitItemToKiosk(), TryGetLinkedTargetOrderForContainer(), Update(), TryGetLinkedTargetOrder(), SignalParticipationByLocking(), Perpetuum.Services.MissionEngine (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, OnAction(), if(), GetDamageBuilder(), ModuleAction(), switch(), PerpetuumException() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, Talk(), PinnedAnnouncement(), SetMemberRole(), SetPassword(), SetTopic(), GetAllChannels() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, BuildCombatModuleActivators(), ReturnToHomePosition(), IsValidAttackPosition(), return(), Perpetuum.Zones.NpcSystem.AI, UpdateHostile(), SetPrimaryDwellTime() (+15 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, foreach(), CleanUpInsurances(), CleanUpOnCorporationLeave(), CountInsurances(), GetInsurancePrice(), GetCorporationInsurances(), GetInsurance() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, ToDictionary(), SetHangarAccess(), SetLogging(), switch(), catch(), AddItem(), AddLogEntry() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): Player.cs, ResurrectAndLoseCargo(), Reload(), OnCombatEvent(), RemoveInvulnerableEffect(), ApplyPvPEffect(), AddInCombatWith(), ApplyEffect() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, ProcessProductionsAsync(), InitProductionDescriptions(), PerpetuumException(), IsProducible(), LoadProductionsInProgress(), AddFacilityToCache(), AddToRunningProductions() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, Perpetuum.Zones.Terrains, OnLayerUpdated(), OnAreaUpdated(), OnLayerAreaUpdated(), OnTileUpdated(), Notify() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, OnInsertToDb(), IsMyTarget(), OnEnterZone(), GetTargetUnits(), OnWarmUpCycle(), OnOnlineStatusChanged(), OnUpdate() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, InitValus(), HasValue(), if(), GetValue(), Update(), OnUpdated() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, UpdateRelatedProperties(), Update(), UpdateAllProperties(), Unequip(), LOSCheckAndCreateBeam(), OnAction(), InitState() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, HandleGetAveragePriceByMarket(), GetTrainingMarketEid(), HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades(), GetGlobalAverageHistory(), GetAllVisibleMarketsFor() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), ResearchLab, ResearchQuery(), ReturnReservedItems(), GetTimeExtensionBonus(), GetFacilityInfo(), GetMaterialExtensionBonus() (+14 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, PackageGenerateAll(), InsertPenaltyPoint(), LogTransaction(), InsertExtensionRemoveLog(), AddExtensionPointsBoostAndLog(), AddExtensionPoints() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, TakeOver(), RemoveFromZone(), Perpetuum.Zones.PBS, _pbsUnit_Dead(), DropLootToZoneFromBase(), ConstructionLevelChange(), AddToDictionary() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitMissionResolveInfos(), if(), InitArtifactInfos(), InitMissionConstants(), InitGeoscanDocuments(), switch(), CollectRandomMissionsByLocation() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, CommitAsync(), EconomyMarketHealthRepository(), EconomyInsuranceRepository(), ClearChanges(), OpenSettings(), MainViewModel(), Logout() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, DamageToPlant(), areaAction(), BuildLayerUpdatePacket(), CountPlantsInArea(), GetMaterialTypeAtPosition(), ForEachAreaInclusive(), GetAvailablePlantTypes() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, AddLeaderboardRewardsAsync(), AddEquipmentSetsMergeAsync(), AddEquipmentSetMembersAsync(), AddEquipmentSetThresholdsAsync(), AddPackageItemsMergeAsync(), AddSeasonMergeAsync() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, TryGetConstructionRadius(), SpreadAssistThreatToNpcs(), SendPacketToWitnessPlayers(), IsPlayer(), Perpetuum.Units, KillAll(), GetCoreTransferred() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): Item.cs, ComputeHeight(), BuildPropertiesDictionary(), AddProperty(), CheckOwnerCharacterAndCorporationAndThrowIfFailed(), Initialize(), GetOrThrow(), GetChangedProperties() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, CacheRunningMissions(), AddMissionInProgress(), AddNewMissionInProgress(), AdministrateNewMission(), GetOrCreateMissionInProgressCollector(), CheckBonusExpire(), foreach() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, AddToDictionary(), ActiveRawCoreState(), ActiveCoreUserNodeState(), WarmUpRawCoreState(), VisitWarmUpState(), Update(), VisitEnergyState() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_use_itemsupply(), Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_pop_npc() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, IsValidAttackPosition(), IsAttackable(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, return(), GetPrimaryUnitLock(), FindNewAttackPosition(), foreach() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): Channel.cs, SendMessageToAll(), SetId(), SetMember(), SetAdmin(), CheckPasswordAndThrowIfMismatch(), CreateNotificationMessage(), Equals() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GiveUpAssignment(), Expired(), GiveToVolunteer(), GetContainer(), SendDeliveryMessage(), RetrieveToBasePublicContainer(), SendCommandWithTransportAssignmentsAndContainer() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, CancelLock(), GetFinishedPrimaryLock(), AddLock(), GetLock(), GetLockPackets(), GetLocks() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, Init(), GenerateMissionAtLocationReport(), ForEachTargetDoSomethingByType(), GetStandingData(), ReadMissionInProgressByGuid(), using(), UpdateMissionStructure() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, SendNodeUpdate(), OnRemovedFromZone(), Perpetuum.Zones.PBS.Turrets, OnUpdateToDb(), TakeOver(), TryCollectCoreConsumption(), ToDictionary() (+12 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, Build(), AddLoot(), PinCodePacketBuilder(), OnEnterZone(), SendPacketToLooters() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToString(), CanInvite(), Factory(), CanSetRole(), CompareGang(), CanKick() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, while(), Touch(), switch(), ToString(), RegisterMapping(), Mapping() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckCombatState(), BuildMessage(), CheckActiveModules(), SendClientMessageOnComplete(), using(), Perpetuum.RequestHandlers.Zone.Containers (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, UnpackMany(), using(), Unpack(), CheckEnablerExtensionsAndThrowIfFailed(), catch(), Initialize() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, InsertPBSLog(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), if(), for(), DoTerraformProtectionForEgg(), CollectConditions() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, OnRemoteChannelDeactivated(), HasFreeBandwidthFor(), GetRemoteChannelByUnit(), if(), GetRemoteChannel(), CloseAllChannels() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, Enqueue(), CorporationMessageSender(), SendToClient(), SendToOnlineCharacters(), SendToCharacters(), while() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamManager(), SteamEncryptedAppTicket_GetUserVariableData(), UnixTimeStampToDateTime(), SteamEncryptedAppTicket_BIsTicketForApp(), ISteamManager, SteamEncryptedAppTicket_BDecryptTicket() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, HarvesterModule(), foreach(), DoHarvesting(), GenerateHeat(), UpdateProperty(), OnGathererMaterial() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, GetMaxReactorPlasmaPrice(), foreach(), GetMarketOrdersCount(), GetMarketOrdersInfo(), CheckSellOrderCounts(), CashInMarketFee() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, action(), CheckKillDistance(), GetPlantInfo(), foreach(), GetBlockInfo(), GetNewPlantRule(), ProcessAll() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnConnectionDeleted(), GetOutgoingLiveSegments(), IsGoodHighwayTarget(), OnConnectionCreated(), GetDebugInfo(), GetConnectedHighwayTargets(), CreateActiveEnergyState() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): Mission.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, ToDictionary(), RandomMission(), Init(), GetMissionAverageSeconds(), GetTypeRelatedExtensionBonus() (+11 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, AdvanceBonus(), return(), Init(), MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, Timeout() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, foreach(), Enter(), Exit(), FillModuleActivators(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, ToCharacter(), ToAll(), ToClient(), ToOnlineCharacters(), WithException(), WithOk(), WrapToResult() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, ToString(), Update(), UpdatePresence(), GetId(), foreach(), AddConfigs() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, GetWinnerCorporation(), Build(), Builder(), AddParticipants(), StabilityAffectBuilder(), IsSystemGenerated() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, GetFiles(), Exists(), CreateDirectory(), CreatePath(), FileSystem(), ToString() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, CanHandleMissionEvent(), AddToDictionary(), AttachToNpc(), AddDirectPresenceToPosition(), OnTargetComplete(), Log(), OnPresenceExpired() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, PlantInfo, IsPlantOnMaximumState(), IsWallInLastFewStates(), Perpetuum.Zones.Terrains.Materials.Plants, IsHealthOnMaximum(), GetHealthRatio() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, Min(), LinearInterpolate(), LimitWithFalloff(), Max(), RotateLeft(), RotateRight(), Ratio() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, if(), DespawnStrategy(), Create(), HasEffectOrPending(), UnitDespawnerCanApplyEffect(), RemoveDespawnEffect() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, SendEntryMessage(), OnPlayerEnterZone(), OnPlayerExitZone(), Perpetuum.Services.Strongholds, using(), UpdatePlayerState() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, Strip(), SapStateAnnouncer(), Perpetuum.Services.EventServices.EventProcessors, IsUpdatable(), BuildTopicFromState(), Abbreviate() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, Perpetuum.AdminTool.Views, NewRobotDialog(), InitializeComponent(), OnPreviewKeyDown(), PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCategoryInventory_Click() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SeedTranslations(), Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), SaveAsync(), OnCloneInventoryChanged(), OnCloneChassisChanged(), NewRobotDialogViewModel() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddPrototypesAsync(), AddTechTreeNodePricesAsync(), AddItemResearchLevelsAsync(), AddTechTreeAsync(), AddDefinitionConfigAsync(), AddComponentsAsync() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, IsEmpty(), GetByDefinition(), ILootItemRepository, Get(), DeleteAll() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), UpdateUnitVisibility(), UpdateVisibility(), Tag(), ShouldFlee(), Perpetuum.Zones.NpcSystem, return() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, IsNPCSpawningOre(), MineralLayer(), MineralNode(), LoadMineralNodes(), RemoveNode(), OnNodeUpdated(), OnNodeExpired() (+10 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, AspMvcAreaAttribute(), AspMvcActionAttribute(), BaseTypeRequiredAttribute(), AspMvcControllerAttribute(), StringFormatMethodAttribute(), PathReferenceAttribute() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, GetCoreDemand(), CoreUseHandler(), DelayedStartState(), Enter(), OnWarmUpCycle(), OnActiveCycle(), if() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, IEntityRepository, GetFirstLevelChildrenByCategoryflags(), GetFirstLevelChildrenByOwner(), GetName(), Update(), GetChildrenCount() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus(), GetRepairRatio(), GetRepairPrice(), if(), GetDockingBase() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, SetupEffect(), UseRemoteChannel(), SyncRemoteChannels(), GetSpawnPosition(), ConsumeAmmo(), CloseAllChannels() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), Get(), CreateLootItemFromRecord(), DeleteAll(), Delete() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, using(), HandleSparkTeleportDevice(), HandleRespecToken(), HandleServerWideEpBooster(), HandleRequest(), HandleLottery() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), ToAggressorAI(), SnapshotFriendlyPositions(), ToHomeAI(), for(), FindNewSupportPositionAsync(), Exit() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): Market.cs, GetTaxChangeLogger(), ForceInsertAveragePrice(), FiniteVendorBuyOrderTakesTheItem(), GetDockingBase(), AddCentralBank(), return(), using() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, OnSelectedRowChanged(), OnFilterTextChanged(), OnSelectedCategoryNodeChanged(), OnIsLoadingChanged(), TryAddNew(), RemoveRow(), OpenNewItemDialogAsync() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, ProduceDirection(), TerraformingOperation(), TerraformingOperationVisitor, tileAction(), ITerraformingOperation, for(), CheckOneTileForSlope() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, foreach(), CompareTo(), for(), FindPath(), while(), ToString() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): Container.cs, if(), foreach(), GetItem(), GetItems(), Save(), using(), catch() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, SelectRewards(), MissionRewardCalculator(), MissionRewardItemSelector(), Perpetuum.Services.MissionEngine.Missions, MissionStandingChangeCalculator(), VisitRandomMission() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, Perpetuum.Services.ProductionEngine, LoadFacilityEidsFromActiveZones(), LoadAllLiveFacilityEids(), InsertProductionComponentsForRobotComponent(), LoadStorageEid(), GetComponentAmountFromSql(), DeleteAllComponentsFromSql() (+9 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, OnUpdate(), if(), OnConnectionDeleted(), OnEnterZone(), GetTargetUnits(), EmitState() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionStructureTarget() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ResetDynamicDespawnTimer(), OnFlockAllMembersDead(), OnFlockAdded(), foreach(), if(), ExpiringPresence() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, PlayerTimeout(), foreach(), Perpetuum.Zones, GetHashCode(), if(), PopulateNewSessionlessPlayers() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, Perpetuum.Modules, GenerateHeat(), LargeDrillerModule(), if(), OnGathererMaterial(), while() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToDictionary(), PayBackBuyOrder(), ReturnMarketItem(), Perpetuum.Services.MarketEngine, GetBaseEid(), Cancel() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, GetItems(), IsDeleteAllowed(), Perpetuum.Containers, OnDeleteFromDb(), ClearAssignmentId(), AcceptVisitor(), AddItem() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, SetBody(), Perpetuum.Groups.Corporations, Rent(), ReadBody(), OnCreateTerraformProject(), IsRegistered(), Delete() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, HasFlag(), ContainsIgnoreCase(), Delay(), GetXmlElementText(), CancelAfter(), string(), ToPrintableXml() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionList(), SendRunningMissionListAsync(), Start(), ServerAddsParticipant(), catch(), AbortMissionByRequest() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, UpdateUnitVisibility(), SentryTurret(), Perpetuum.Zones.RemoteControl, OnUpdate(), OnUnitLockStateChanged(), IsHostileFor() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextFloat(), NextString(), NextLong(), NextInt(), using(), NextTimeSpan() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), ReadAllLines(), ReadAllBytes(), IFileSystem, MoveFile(), Perpetuum.IO (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CleanupAllAttackers(), CheckState(), CheckReinforcements(), CheckMessage(), if(), OreNpcSpawner() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Init(), GetNpcLootInfos(), GetIntrusionLootInfos(), if(), Perpetuum.Services.Looting, foreach() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, DoGetRelicListDictionary(), Start(), RefreshBeam(), Perpetuum.Services.Relics.RelicManagers, RollNextSpawnTime(), ZoneRelicManager() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, RegisterCreator(), GenerateNewFlagsMap(), foreach(), if(), for(), DrawPassableInGreen(), DrawPixels() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetHomePosition(), GetBehavior(), OnMemberDead(), GetSpawnPosition(), switch(), SpawnAllMembers(), RemoveAllMembersFromZone() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, catch(), AddProperty(), AcceptVisitor(), CalculateEp(), GenerateHeat(), DrillMineralEventInfo(), CreateBeam() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, SetSelectableSpotAmount(), switch(), Perpetuum.Services.MissionEngine, LoadByZoneId(), GetTerminalSpotsFromZone(), Init(), GetMissionSpotsFromUnitsOnZone() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUnitLockStateChanged(), IsHostile(), IsHostileFor(), OnBeforeRemovedFromZone(), IndustrialDrone(), EjectCargo() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetDamaged(), LootItemBuilder(), if(), Create(), Build() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, KillOnDistance(), GrowPlants(), ForEachInCube(), if(), for(), DamageWall(), Check() (+8 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, SpawnRandomFlock(), Update(), OnFlockAllMembersDead(), if(), OnFlockAdded(), LoadFlocks() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), Perpetuum.Services.Relics, RemoveFromZone(), OnRemovedFromZone(), OnUpdate(), BuildAndAddToZone(), AbstractRelic (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, if(), GetNextWeather(), GetCurrentWeather(), GetRandomWeather(), Subscribe(), SendWeatherUpdate() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, sizeof(), Send(), AppendTarget(), AppendLong(), AppendInt(), CombatLogPacket() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, GetTargetsByPosition(), ApplyFieldEffect(), foreach(), CheckDeploymentAndThrow(), FieldStealthEffectGenerator(), AddProperty() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetUnlockedSparkData(), GetActiveSparkId(), GetUnlockedSpark(), GetSpark(), ActivateSpark(), ResetSparks(), IsSparkUnlocked() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, if(), GetLayerTypes(), for(), HasFlag(), Any(), ToString() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, CalculateValue(), BlobEmissionProperty(), BlobEmissionModulatorModule(), BlobEmissionRadiusProperty(), AcceptVisitor(), switch() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, SapAttackerSpawner(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), GetActiveReinforcments(), foreach(), GetHomePos() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, CountNonEnabledDefinitions(), GetByEid(), foreach(), GetAll(), Get(), Perpetuum.EntityFramework (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), foreach(), EntityRepository(), while(), Perpetuum.AdminTool.Entities, LoadDefaultsAsync() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, foreach(), EnqueSuccesLogInfo(), FlushInsertList(), FlushLogInfos(), MissionResolveTester(), Init() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, Perpetuum.Services.ProductionEngine, if(), GetFacilityAndCheckDocking(), PBSFacilityConnected(), Start(), RefreshPBSFacility() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnFilterTextChanged(), OnSelectedRowChanged(), OnRowPropertyChanged(), MatchesFilter(), ResolveEntityName(), ResolvePresenceName(), ReloadAsync() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Start(), MakeRelic(), Perpetuum.Services.Relics, RollNextSpawnTime(), IsSpawnTooClose(), GetRelicCount(), GetRelicListDictionary() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, An_unparseable_string_reports_nothing(), A_string_the_driver_accepts_reports_nothing(), A_reported_keyword_can_be_found_in_the_original_string(), Absent_or_blank_input_reports_nothing(), A_keyword_no_list_could_have_predicted_is_reported(), Every_rejected_keyword_is_reported_in_one_pass() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnReloadClick(), OnSaveClick(), OnStructuredEditClick(), OnDiscardClick(), if() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, CanExport(), RobotTemplatesViewModel(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), RemoveRow(), OnIsLoadingChanged(), ExportTemplateAsync() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): Gate.cs, ToDictionary(), UseItem(), Save(), OnRemovedFromZone(), Rename(), PerpetuumException(), Perpetuum.Zones.Gates (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeactivate(), BuildActivate(), Perpetuum.AdminTool.Seasons, BuildUpsertActivityRate(), BuildInsertObjective(), BuildDeleteTier(), BuildInsertLeaderboardReward() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitService, ZoneUnitServiceFactory(), IZoneUnitService, AddUserUnit(), if(), GetAll() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetAllSparkTeleports(), foreach(), Get(), DeleteAndInform(), CreateSparkTeleport(), GetMaxSparkTeleportCount() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, catch(), CanRecalculate(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RecalculateNowAsync(), QueueSave() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadActiveLast7DaysAsync(), Perpetuum.AdminTool.Seasons, LoadTop10LeaderboardAsync(), LoadObjectiveCompletionAsync(), LoadAvgPointsPerDayAsync(), LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, RemoveEffectsByCategory(), ProcessNewEffects(), ProcessExpiredEffects(), RemoveEffectByToken(), Perpetuum.Zones.Effects, Apply(), CanApplyEffect() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithToken(), Perpetuum.Zones.Effects, Factory(), EnableModifiers(), WithTargetSelector(), WithPropertyModifiers(), WithRadiusModifier() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, BuildTopicFromState(), Abbreviate(), BuildChatAnnouncement(), switch(), UpdateState(), Strip(), GetNpcName() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteEscapedString(), writeAction(), WriteDecimal(), WriteArray(), WriteULong(), WritePosition(), WriteFloatBytes() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, RemoveComment(), IsIPv4(), Perpetuum, IsNickAllowedForPlayers(), IsAttributeName(), Clamp() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), exceptionFactory(), Equals(), Guard(), ThrowIfNullOrEmpty(), ThrowIfError() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, Perpetuum.Zones.Teleporting, OnEnterZone(), MobileTeleport(), OnUpdate(), GetTeleportDescriptions(), ApplyTeleportCooldownEffect() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, while(), ZoneTerraformTest, GetSlopeFromBuffer(), CheckOneTileBySlope(), foreach(), for(), TryDoOperationAndCheckAffectedBySlope() (+7 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): Egg.cs, StartProgressBar(), UseItem(), SendBeamToPlayer(), Validate(), CheckSummoners(), AcceptVisitor(), RemoveSummoner() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, IsValidCoverPosition(), FindCoverPosition(), IsAtScreenTarget(), FindScreenPath(), FindNewCoverPositionAsync(), SelectScreenFriendly(), ToAggressorAI() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, GetHashCode(), FindPathAsync(), FindPath(), Perpetuum.PathFinders, OnPathFinderDebug(), PathFinderNodePassableHandler() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, Enter(), OnApplyEffect(), Init(), if(), EnergyStateFactory(), WarmUpEnergyState(), RemoveCurrentEffect() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, OnHeadDefinitionChanged(), for(), ModuleData, OnChassisDefinitionChanged(), CategoryFlagsMask(), while(), TrySerialize() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, if(), GetBySchool(), GetDockingBaseEid(), GetFreelancerCorporation(), GetDockingBase(), AddNewCharacter() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, ConsumeAmmo(), BlurTerraformingOperation(), LevelTerraformingOperation(), GetTerraformingOperation(), if(), OnAction() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, while(), OnDataContextChanged(), OnAddKeyClick(), InitializeComponent(), OnAddLanguageClick(), foreach(), Perpetuum.AdminTool.Views (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetID(), GetByNameFromDB(), GetEP(), GetByIDFromDB(), GetFaction(), ToDictionary() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, ToDictionary(), SetRedeemed(), RedeemPackBySelection(), ListGoodiePacks(), RedeemableItem(), Perpetuum.Services.Relay, LoadRedeemableItemById() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, OnSelectedRowChanged(), MatchesFilter(), catch(), OnFilterTextChanged(), OnRowPropertyChanged(), TryAddNew(), RobotTemplateRelationsViewModel() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, Perpetuum.Groups.Gangs, RemoveMember(), OnGangMemberRemoved(), PerpetuumException(), SetRole(), if() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, WaitForStop(), SteamManager(), switch(), TerrainFactory(), TryInitUpnp(), using(), PerpetuumBootstrapper (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), AddProperty(), GetExplosionRadius(), CalculateCleanDamages(), WeaponAmmo, UpdateCleanDamages() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, LoadUnitOrThrow(), LoadUnit(), GetStationService(), GetTrainingDockingBase(), GetPublicContainer(), GetProductionFacilities() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, CreateSet(), AddMember(), AddThreshold(), RemoveThreshold(), RenameSet(), RemoveMember(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonStatus(), var(), SeasonAddLeaderboard(), Perpetuum.Services.Channels.ChatCommands, SeasonActivate(), SeasonInfo(), SeasonCreate() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, The_command_type_is_inferred_from_whether_the_text_contains_a_space(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Perpetuum.Tests.Unit, Parameters_are_passed_through_by_name(), ExecuteScalar_returns_the_first_column_of_the_first_row(), DbQueryTests() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, foreach(), Delete(), AcceptVisitor(), for(), Update(), Insert() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository, USING(), if(), VALUES(), return(), TierDistributionRow(), ObjectiveCompletionRow() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, IEscalatingFlocksReader, GetFlocksForPresenceLevel(), foreach(), GetMaxLevelForPresence(), GetByPresence(), Init() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, MoveToFolderById(), if(), GetAll(), MineralScanResultRepository(), InsertOrThrow(), values() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), SpawnFlock(), OnUpdate(), CreateDelayState(), GetSummonerPlayer() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), ToDictionary(), FieldTerminal(), catch(), AcceptVisitor(), GetPublicContainer() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsCorporationMember(), GetCharacterMembers(), GetOrThrow(), if(), GetByCorporation(), PrivateAlliance (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, GetStandingForCharacter(), DeleteNeutralStandings(), GetAll(), Delete(), foreach(), InsertOrUpdate() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), IsInRangeOfBaseOrTeleports(), FindStartPosition(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, KeepOutDist(), IsValid(), NormalizeNoise() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Area.cs, AddBorder(), FromRectangle(), ForEachXY(), ContainsInInnerCircle(), Perpetuum, GetRandomPosition(), GetPositions() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Insert(), GetAllChannelNamesByCharacter(), GetAllByCharacter(), if(), HasMembers(), Delete() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, OnRowPropertyChanged(), MatchesFilter(), NpcLootViewModel(), OnFilterTextChanged(), catch(), SaveAll(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), UpdateDecorSql(), SpreadDecorChanges(), DeleteDecor(), DecorObjectsToDictionary(), SampleDecorEnvironment() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, if(), Build(), Factory(), SetLandingSpot(), SetActive(), SelectTypeByZones(), SetId() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, GetByEid(), CalculateVolume(), EntityDefault(), Exists(), Get(), TryGet() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, Remove(), GetStandingsList(), Init(), ReloadStandingForCharacter(), Perpetuum.Services.Standing, TryGetStanding(), WriteStandingLog() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoRepository(), Position(), RelicSpawnInfo(), RelicSpawnInfoReader(), Perpetuum.Services.Relics, if() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, InitCollection(), foreach(), if(), GetEffects(), CanApplyEffect(), ZoneEffectHandler() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, IGrowingPresence, foreach(), if(), GrowingPresence(), for(), LoadFlocks() (+6 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadPriceIndexAsync(), LoadBasketAsync(), if(), LoadMarketDataAsync(), LoadAgeBucketsAsync(), EconomyMarketHealthRepository() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, NewMassMailCount(), foreach(), if(), ListFolder(), DeleteMail(), return() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, while(), InRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckActiveModules(), if(), CheckContainerType() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AddMissionInProgress(), AnyMissionFromTheListRunning(), RemoveMissionInProgress(), Reset(), NofRunningMissions(), IsMissionCurrentlyRunning() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Slice(), if(), for(), Intersect(), FromRadius(), Distance() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, fixed(), Dispose(), CreatePacket(), StartSending(), Send(), switch(), Perpetuum.Network (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, GetCategoryFlagsTree(), GetCategoryFlagsMask(), foreach(), CategoryFlagsExtensions(), return(), IsCategory() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateDebugBeam(), CreateBeam(), CreateAlignedDebugBeam(), CreateBeams(), builderAction(), SendBeamsToPlayer() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, IsOnline(), foreach(), Contains(), Get(), OnSessionDisconnected(), Perpetuum.Services.Sessions, Start() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Perpetuum.Host, HostShutDownManager(), CreateShutdownTask(), if(), CancelShutdown(), StartShutdown() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, NpcSpawnEventHandler(), GetHomePos(), GetNextWave(), HandleMessage(), foreach(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, FindSpawnPosition() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, foreach(), AddBasketItem(), CanRefresh(), EconomyMarketHealthViewModel(), catch(), QueueSaveBasketItem() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): Position.cs, Equals(), for(), GetUlongHashCode(), DirectionTo(), GetRandomPositionInRange2D(), Position(), IsWithinRangeOf2D() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, Position(), SaveLayers(), Perpetuum.Zones, if(), GetPassablePositionFromDb(), GetPosition() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), MineralNodeRepository(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert(), Update(), NullMineralNodeRepository (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, RefreshNowAsync(), LoadPricingTraceAsync(), LoadTradeListAsync(), Perpetuum.AdminTool.AutoMarket, LoadOrdersAsync(), LoadGatherBreakdownAsync(), LoadConfigAsync() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, MatchesFilter(), catch(), RemoveSelected(), OnSelectedRowChanged(), ReloadAsync(), PresencesViewModel(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, UpdateUsedComponents(), ToString(), GetPrototypeDefinition(), CreateRefineResult(), Factory(), SpawnRequiredComponentsAdmin(), Perpetuum.Services.ProductionEngine (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, GetCharacterWizardInfo(), Factory(), DoTeleport(), foreach(), CreateRewardItems(), switch() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, foreach(), AllianceNameOrNickTaken(), AllianceRoleHistory(), switch(), GetAllianceInfo(), if() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverAsync(), RenewMappings(), ReleaseSessionMappings(), ReleaseAll(), NatDiscoverer, DiscoverDevicesAsync() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, RemoveAt(), FakeDbCommand(), Perpetuum.Tests.Fakes.Data, IndexOf(), ExecuteReader(), ExecuteNonQuery() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, DoAoeDamage(), DoAoeDamageAsync(), FindPassablePointInRadius(), FindWalkableArea(), ILayerFileIO, using(), ToWorldPosition() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, UpdatePseudoThreats(), return(), RemovePseudoThreat(), SmartCreature(), RecalculateOptimalCombatRange(), RecalculateMaxCombatRange(), foreach() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), Start(), Perpetuum.Services.MissionEngine, switch(), if(), Factory() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, BuildSummary(), SaveAsync(), SeedTranslations(), OnCloneSourceChanged(), Perpetuum.AdminTool.ViewModels, nameof(), InitializeAsync() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, Perpetuum.AdminTool.ViewModels, RemoveItem(), SaveNewPackage(), BuildEnglishNameMap(), AddItem(), OnFilterTextChanged(), LoadAsync() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, ConsumeAmmo(), AddProperty(), AddEffectModifier(), CalculateValue(), UpdateProperty(), MiningProbeAccuracy() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, OnInsertToDb(), IsBetterThanOther(), if(), LookUpTargetFromConfig(), CheckTargetForForgeAndThrowIfFailed(), SetTargetFromConfig() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), UpdateGrid(), ForceUpdateGrids(), DequeueNewUpdates(), EnqueueNewUpdates(), TerrainUpdateNotifier() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), GetPosition(), GetRelicInfo(), Init(), Perpetuum.Services.Relics, SetAlive() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, if(), Create(), foreach(), Perpetuum.Reactive, OnCompleted(), OnError() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Receive(), Search(), RaiseDeviceFound(), while(), if(), CloseUdpClients() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, ActiveLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, lock(), if(), ProcessLayerActions(), RunAction() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, UpdateOrDeleteItem(), UpdateProgess(), while(), SubmitItem(), IncrementPlayerScore(), IsInRangeOf3D(), Perpetuum.Zones.Intrusion (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, AddProperty(), foreach(), if(), AcceptVisitor(), RemoteCommandTranslatorModule(), SetupEffect() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, AddOverheatEffect(), Decrease(), Perpetuum.Robots, ItemPropertyModifier(), OverheatHandler(), lock() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SendMessageToAll(), ZoneSetTilesControl(), using(), LockOrUnlockZoneLayers(), SwitchZoneDegrade(), HandleLocalRequest(), CheckZoneId() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, DeleteDecor(), DecorObjectsToDictionary(), SpreadDecorChanges(), UpdateDecorSql(), SpreadDecorDelete(), InsertDecorSql(), DeleteDecorSql() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadTree(), Perpetuum.EntityFramework, LoadRawTree(), Update(), LoadByOwner(), GetChildrenCount(), GetFirstLevelChildrenByOwner() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, GetPureCorporationFromAllianceByPostFix(), GetByAlliance(), GetAllianceName(), GetMegaCorporationEids(), GetCorporationName(), Perpetuum.Groups.Corporations, LoadAllianceRaces() (+5 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, GetAll(), foreach(), Delete(), ToDictionary(), ResumeProduction(), PauseProduction(), ProductionInProgressRepository() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), while(), FloodFill(), Distance(), DirectionTo(), GetNonDiagonalNeighbours(), return() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, SaveServerInfoToDb(), if(), Perpetuum.Services.Relay, PostCurrentServerInfoToWebService(), IServerInfoManager, Deserialize() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, SendDrawFunctionFinished(), MissionTargetSuccessLogEntry, FromRecord(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SendBitmapFinished(), DrawOneCategory(), DrawMissionTargetLog() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Clear(), AddOrUpdateIndustrialTargetWithValue(), IndustrialValueManager, foreach(), GetMostValuableTarget(), Contains() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, CancelLogout(), Stop(), SendPacket(), SendBeamIfVisible(), ResetLogoutTimer(), SendBeam() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), GetDestinations(), GetDestination(), foreach(), ToString(), IN(), Perpetuum.Services.RiftSystem (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, CreateWarmUpEnergyState(), CreateActiveEnergyState(), AcceptVisitor(), Perpetuum.Zones.PBS.ProductionNodes, OnEnterZone(), OnUpdate(), IsContributing() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, OnUpdate(), Kill(), OnEnterZone(), Initialize(), IsMedicineLeft(), GetWallHealerCycleTime() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithSource(), WithBulletTime(), WithState(), WithTarget(), WithSlot(), IBeamBuilder, Build() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToString(), CreateFlock(), AddDebugInfoToDictionary(), ClearFlocks(), ToDictionary(), LoadFlocks() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, CreateGang(), ChangeLeader(), JoinMember(), DisbandGang(), GetGang(), IGangManager (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), IsRoamingPosition(), for(), FindSpawnPosition() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), Refinery, GetFacilityInfo(), GetAdditiveComponent(), RefineQuery(), GetMaterialMultiplier() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, FindSpawnPosition(), CheckTimer(), NextWaveReady(), IsLocalRadiusClearForBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, RunTask(), IsValidSpawnPosition() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitBlurTerraformingOperation(), Update(), switch(), Point(), using(), Perpetuum.Zones.Terrains.Terraforming, FeedbackTypeSelector (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, GetUnitsWithinRange2D(), foreach(), Perpetuum.Units, GetVisibleUnits(), IsDetected(), IsVisible(), IsInRangeOf3D() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, Stop(), TypedParameter(), foreach(), if(), catch(), InitContainer(), InitGame() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, catch(), using(), Update(), Stop(), Perpetuum.Services.Insurance, Refresh() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Update(), Init(), Start(), TakeSnapshot(), Stop(), Perpetuum.Services.Economy (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), Update(), DirectClear(), Clear(), Push(), Perpetuum.StateMachines (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, if(), while(), PresencesView(), Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetProbeInfo(), GetMaxRegisteredCount(), SendDeviceDead(), SetDespawnTime(), ReloadRegistration(), OnDeviceDead(), IsAllProbesVisible() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), PBSTerritorialVisibilityHelper(), Init(), if(), OnSave() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, CheckDefinitionRelatedConditionsOrThrow(), catch(), OnSummonSuccess(), OnDead(), Initialize(), OnRemovedFromZone(), OnEnterZone() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo, HandleRequest(), if(), using(), CheckActiveModules() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, DeleteFolder(), DeleteMail(), ListMails(), SendWelcomeMailBeginTutorial(), NewMailCount(), MoveToFolder(), Perpetuum.Services.Mail (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralConfigurationReader, MineralConfiguration, MineralConfigurationReader, IMineralConfiguration (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), DataRecordStepper(), Contains(), default(), RecordToDictionary(), Perpetuum.Data, RecordsToDictionary() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetActivePresence(), for(), NotImplementedException(), GetNextPresence(), GetAllActivePresences(), HasActivePresence() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ItemProperty(), ToDictionary(), ToDebugString(), Perpetuum.Items, ToPropertyModifier(), AppendToPacket() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, if(), HandleRequest(), using(), RelocateItems, Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), AddItem(), AcceptVisitor(), if(), Perpetuum.Groups.Corporations, OnLoadFromDb() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, Perpetuum.Items.Templates, if(), GetRelatedTemplateOrDefault(), GetRandomDummyDecoyOthers(), GetRandomByMissionLevelAndRaceID(), GetRelatedTemplate() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), Perpetuum.Groups.Corporations, GetLandMineEids(), GetMaximumProbeAmount(), GetProximityProbeEids(), GetOrThrow() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyFalloff(), GetParentRobot(), if(), ModifyCycleTime(), GetParentModule(), GetOrLoadParentEntity() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateUnitVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, OnUpdate(), OnAggression(), IsHostileFor(), AcceptVisitor() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), if(), HandleRequest(), CheckFieldTerminalRange() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToCharacters(), SendToAccount(), SendToCharacter(), SendToAll(), SendByCorporationRole() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Visit(), GetEntityDefaults(), if(), HandleRequest(), Build(), catch() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), HandleRequest(), if(), UnstackAmount, catch() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, for(), FloodFill(), while(), foreach(), Grid(), GetCells() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Update(), RemovePlayer(), ProcessQueueAsync(), foreach(), GetQueueInfoDictionary(), ProcessQueue(), Perpetuum.Zones (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetRenewRequired(), OnApplyingEffect(), RemoveEffect(), CanApplyEffect(), Perpetuum.Modules.EffectModules, if() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, HasFlag(), AppendToPacket(), Unit, UnitStates(), return(), Perpetuum.Units (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PerpetuumException(), GetCorporationHangarRentInfo(), Perpetuum.Containers, if(), GetParentDockingBase(), AddItem() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetRequiredExtensions(), GetExtensionName(), GetExtensionsByAggregateField(), GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetExtensionIDByName(), GetExtensionByName() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), Perpetuum.AdminTool.Economy, LoadSnapshotsAsync(), LoadTotalNicAsync(), LoadTop10CorpAsync() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendTerrainData(), Stop(), EnqueueLayerUpdates(), CancelLogout(), SendPacket(), Perpetuum.Zones (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, ToDictionary(), Perpetuum.Zones.PBS.Connections, GetDisplayType(), GetAsUnit(), InsertToDb(), return(), DeleteFromDb() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateInteractionBeam(), AcceptVisitor(), catch(), CanUseAndCheckError(), Update(), IsInAlarmSwitchRange(), Perpetuum.Services.MissionEngine.MissionStructures (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToString(), ToDictionary(), CollectMyMissions(), MissionAgent(), GetConfigMissionsByCategoryAndLevel(), if() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, UnregisterMapping(), Touch(), ReleaseSessionMappings(), if(), ReleaseAll(), Open.Nat, RegisterMapping() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), TargetSelectionValidator(), IsTargetSelectionValid(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LoadAllValidators(), ITargetSelectionValidator (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, Get(), Exists(), Perpetuum.EntityFramework, TryGet(), GetDefinitionsByCategoryFlag(), GetByCategoryFlags() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithAllDamageTypes(), DamageInfo(), Perpetuum.Modules.Weapons, foreach(), IDamageBuilder, Damage(), CalculatePlantDamages() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), IsUnitWithCategoryInRange(), GetUnits(), IsOverlappingWithCategory(), IsAnyConstructibleWithinRadius2D(), GetUnitsWithinRange2D(), GetStaticUnits() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, BuildDeleteThreshold(), BuildDeleteSet(), BuildDeleteMember(), Perpetuum.AdminTool.EquipmentSets, BuildInsertMember(), BuildInsertSet() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, FromRecord(), CheckStanding(), ToString(), ToDictionary(), Perpetuum.Services.MissionEngine.Missions, MissionProgressUpdate (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, EnqueueCompletionSource(), ClientConnection(), Connect(), SendHandshake(), Send(), SendAsync() (+4 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, IChannelLogger, ChannelLogger(), ChannelLoggerFactory(), Perpetuum.Services.Channels, MemberJoin(), if() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), Start(), RemoveFirstProcess(), IProcessManager, if(), foreach() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Perpetuum.Items, ArgumentOutOfRangeException(), NormalizeExtensionBonus(), AppendToPacket(), Multiply(), ToDictionary(), ToString() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, GetTargetPlantType(), Deploy(), catch(), foreach(), CountNonDiagonalPlants(), using(), PerpetuumException() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, TimedProcess(), ToCompositeProcess(), while(), ToAsync(), Perpetuum.Threading.Process, if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnTakeOver(), if(), SAPPlayerInfo(), foreach(), OnRemove(), using(), BroadcastSAPInfoPacket() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, foreach(), Contains(), Clear(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, if() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, using(), Start(), Update(), SubmitMore(), IsPointWithinRange(), GetLiveHighwaySegments(), Factory() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, Perpetuum.Zones.RemoteControl, RemoveFromZone(), OnUpdate(), RemoteChannelDeactivated(), OnBeforeRemovedFromZone(), SetBandwidthUsage(), Scoop() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, ClearRole(), GetHighestContainerAccess(), CleanUpCharacterPBSRoles(), CleanUpHangarAccess(), SetRole(), IsAnyRole(), HasRole() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, GetDebugInfo(), CreateWarmUpEnergyState(), GetChargeAmount(), CreateActiveEnergyState(), TryCollectCoreConsumption(), OnUpdate(), Perpetuum.Zones.PBS.ArmorRepairers (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), CorporationTechTreeLogger(), GetLogEventRecords(), LogEventBase() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetRandom(), TryInvokeStrategy(), TargetWithinOptimal(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetMostHatedOrClosest(), primaryLockSelectionStrategy(), GetStrategy() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): Module.cs, UpdateProperty(), Unequip(), ParentIsPlayer(), SimulateRobotPropertyModifiers(), GetPropertyModifiers(), GetPropertyModifier(), Perpetuum.Modules (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, catch(), PmpSearcher(), PmpNatDevice(), Open.Nat.Pmp, Discover(), foreach() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, if(), DropLootFromSecondaryDefinitionToZone(), HandleMissionEvent(), AttachToUnit(), foreach(), ToDictionary(), ToString() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), OnValidate(), OnBuild(), ModulesFromDictionary(), Perpetuum.Items.Templates, ItemsFromDictionary(), CreateFromDictionary() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, while(), IsNeighbouring(), Perpetuum.Collections.Spatial, GetNeighbours(), ToArea(), ToString(), GetHashCode() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Perpetuum.Groups.Gangs, Insert(), DeleteMember(), GetAll(), GetGangIDByMember(), Get(), Update() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, InitializeComponent(), catch(), ConnectionSettingsWindow(), if(), Perpetuum.AdminTool.Views, OnSaveClick() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, InsertStandingLog(), GetAll(), GetStandingForCharacter(), InsertOrUpdate(), GetStandingLogs() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Visit(), Perpetuum.Zones.Scanning.Modules, foreach(), ContainerScanner(), OnTargetScanned(), if() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, Perpetuum.Services.RiftSystem, GetMaxRifts(), GetMaxLevel(), GetZoneConfig(), CreateZoneRiftConfigFromRecord(), GetForZone() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, if(), TryGet(), SelectById(), Perpetuum.Services.ExtensionService, GetEnumerator(), CharacterExtensionCollection() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, if(), FindRelicPosition(), GetNextRelicType(), for(), RollNextSpawnTime(), OutpostRelicManager() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IChannelMemberRepository, Get(), Delete(), GetAllByCharacter(), HasMembers(), IsMember() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, DocumentedNames(), Every_documented_function_exists(), StoredProcedureConformanceTests, Perpetuum.Tests.Integration.Schema, ProcedureNameFromDocumentedFileName(), RoutineNames() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, while(), Remove(), RemoveEffects(), Update(), OnEffectChanged(), if(), ContainsEffect() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, FindSpawnPosition(), FindNextRoamingPosition(), CompareTo(), foreach(), TryGetMinSlope(), ToString(), GetHashCode() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), foreach(), CalculateHashCode(), Perpetuum.Data, while(), Update() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, Perpetuum.Zones.Teleporting, ToDictionary(), TeleportColumn(), OnEnterZone(), GetSourceList(), AcceptVisitor() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigReader(), Perpetuum.Services.Relics, RelicZoneConfig(), RelicZoneConfigRepository(), GetZoneConfig(), CreateRelicZoneConfigFromRecord() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Perpetuum.Accounting, PerpetuumException(), return(), Update(), Insert(), GetAll(), GetAccessLevel() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, ReadXmlResponse(), Open.Nat.Upnp, UpnpNatDeviceInfo(), switch(), lock(), for(), IsValidClient() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, InitializeComponent(), FlocksView(), if(), Perpetuum.AdminTool.Views, OnReloadClick(), OnAddClick() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, SetStanding(), TryGetStanding(), IStandingHandler, ReloadStandingForCharacter(), Perpetuum.Services.Standing, GetStandingLogs() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), OnFlockAdded(), Log(), OnFlockRemoved(), OnUpdate(), foreach(), CreateAndAddFlock() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, OptionalPropertyChangeEventHandler(), if(), GetEnumerator(), GetUpdatedProperties(), Get(), OnPropertyChanged() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, if(), CreateBeam(), GetLineOfSight(), AddProperty(), HandleOffensivePVPCheck(), ActiveModule(), ModifyValueByOptimalRange() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, Perpetuum.ServerService2, catch(), if(), ExecuteAsync(), StartServer(), StopServer() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), PerpetuumException(), return(), if(), CanPayOut(), CanTransfer(), GetMemberRole() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), if(), GetColorBySpotType(), DrawWorstSpotsMap(), WriteReportByType() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Tile, Position(), ToPosition(), SampleEnvironment(), ToDictionary(), Perpetuum.Zones.Environments, CollectEnvironmentData() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, GetInfos(), for(), Generate(), foreach(), GetGenerators(), Perpetuum.Services.Looting (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), Factory(), if(), HarvestPlant(), PlantHarvester() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Subscribe(), Perpetuum.Zones.Beams, Remove(), if(), Clear(), BeamService() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Perpetuum.Services.MissionEngine.MissionStructures, GetIssuerCorporationByCategory(), FromRecord(), Insert(), Init(), ContainerLocator, ToString() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Update(), CalculateValue(), if(), Perpetuum.Zones.Blobs, BlobHandler(), ApplyBlobPenalty() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetDockingBase(), CreateSystemStorage(), CheckFacilitySlots(), foreach(), InitConnected(), GetStorage(), if() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, Perpetuum.Modules, NoxModule(), OnError(), OnAction(), if(), AcceptVisitor() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToDictionary(), Perpetuum, if(), return(), GetHashCode(), Extension() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, Perpetuum.Zones.RemoteControl, IsDetected(), IsInRangeOf3D(), IsQualifyingTarget(), if(), GetVisibleUnits() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, UpdateCategory(), RemoveComponent(), LoadFromClone(), foreach(), Initialize(), if() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Update(), foreach(), Stop(), Start(), Perpetuum.Threading.Process, AnonymousProcess() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Factory(), Expired(), CombatLogger(), catch(), Update(), if() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, UpdateIndustrialTarget(), WriteLog(), Update(), ToRetreatIndustrialDroneAI(), ReturnToHomePosition(), if() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, while(), LoadNicOutLast30Async(), if(), LoadActivePlayerCountAsync(), LoadAsync(), LoadInsuranceCoverageAsync() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, DoSiegeCorporationSharePayOut(), catch(), AddOwnerIncome(), Perpetuum.Zones.Intrusion, GetMySitesLog(), foreach() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, When(), Perpetuum.Tests.Fakes.Data, Record(), lock(), RowsAffectedFor(), Install() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDistance(), ComputeRetreatDestination(), Enter(), FillModuleActivators(), Update(), WriteLog() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnDeleteEntityClick(), OnDiscardClick(), OnPickCategoryClick(), OnSaveClick(), OnAddStatClick(), InitializeComponent() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, foreach(), RawSqlChange(), Perpetuum.AdminTool.Packages, BuildDeletePackage(), BuildDeletePackageItem(), BuildInsertPackageItem() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): Egg.cs, foreach(), Enter(), BeginSummonState(), Exit(), AddSummoner(), Summoner(), Update() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, RawSqlChange(), if(), ComputeDeleteChanges(), ComputeChanges(), foreach(), BuildStatChanges() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertInt(), ConvertEnumerableStringObject(), converter(), ConvertFloat(), switch(), foreach(), if() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, if(), CompareTo(), GetHashCode(), Equals(), return(), ToString() (+3 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, CheckCpuForModule(), GetPropertyModifier(), CamouflageUpdate(), CheckPowerGridForModule(), InitProperties(), BuildPropertiesDictionary() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Enter(), AddUnit(), GetUnit(), IZone, SetGang(), Perpetuum.Zones (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, SetBalance(), Perpetuum.Accounting, AccountWallet(), OnCommited(), if(), OnBalanceUpdating() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, if(), ConfigOnlyAllowAdmins(), Build(), Factory(), RelayInfo, RelayInfoBuilder() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Perpetuum.Tests.Fakes.Data, Close(), Dispose(), Open(), FakeDbConnection(), CreateCommand() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, if(), Perpetuum.Collections.Spatial, for(), GetNodes(), GetItems(), QuadTreeNode() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, LoadFromClone(), foreach(), if(), HasDuplicateConfigColumns(), AddConfigRow(), Initialize() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, foreach(), WeatherEventListener(), StrongholdPlayerStateManager(), WeatherService(), Perpetuum.Bootstrapper.Modules, ZonesModule (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), OnRollbackTransaction(), OnSaveToDb(), OnCompletedTransaction(), Entity(), BaseInfoToDictionary(), if() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddLanguage(), TryAddKey(), Save(), Load(), InvalidOperationException(), RemoveRow(), Perpetuum.AdminTool.Translations (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToString(), IZoneConfigurationReader, GetAll(), Perpetuum.Zones, GetStorage(), ToDictionary() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, GetSpecificMappingAsync(), catch(), GetExternalIPAsync(), GetAllMappingsAsync(), RegisterMapping(), ToString(), UnregisterMapping() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Start(), foreach(), EnqueueMove(), Perpetuum.Players, ProcessQueue(), IsUpdateValid() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetPlantInfoForClient(), if(), GetWinnerPlantTypeBasedOnFertility(), GetPlantRule(), GetSpreadingBasedWinnerPlantType(), foreach() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Stop(), while(), Update(), foreach(), Perpetuum.Services.EventServices, AttachListener(), Log() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifactsByMissionGuid(), ArtifactRepository() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), foreach(), Delete() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, ApplySnapshot(), EntityDefaultRow(), OnIsQueuedChanged(), EntityDefaultSnapshot, CreateNew(), RefreshOriginalFromCurrent() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, foreach(), Clear(), for(), if(), Perpetuum.RequestHandlers.Zone, SetRadiusOnTeleports() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, WriteLog(), ReturnToLocalPublicContainer(), if(), PaybackHalfCollateral(), GetLocalPublicContainer(), PaybackReward(), PaybackCollateral() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, SubtractFromWallet(), if(), walletFactory(), Perpetuum.Accounting.Characters, TransferCredit(), CharacterWalletHelper() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostile(), ActiveCoreState(), Enter(), EnergyStateFactory(), if(), OnUpdate(), PBSTurret() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, NewBuilder(), if(), Start(), Dispose(), Perpetuum.Zones.Beams, BeamBuilder() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), GetOrLoadRobotForCharacter(), if(), GetRobot(), RobotHelper(), LoadRobotOrThrow() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, foreach(), AffectedTile(), EnqueueTerraformingOperation(), DequeueTerraformingOperations(), SendAffectedPositions(), TerraformHandler(), while() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName(), HandleRequest(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendInt(), AppendByteArray(), AppendGuid(), AppendByte(), if(), for(), ReadBytes() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), NewItemDialog(), PickCalibrationCategory_Click(), PickAttributeMain_Click(), OnPreviewKeyDown(), Perpetuum.AdminTool.Views (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetOnlineStatus(), OnOnlineStatusChanged(), OnConstructionLevelChanged(), SendAttackAlert(), SendNodeUpdate(), OnOrphanedStateChanged(), if() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, AggregateFieldExtensions(), switch(), if(), IsPublic(), return(), GetFormula() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Insert(), GetCommon(), Update(), Perpetuum.Services.Sparks.Teleports, GetAllByCharacter(), Delete(), Get() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), using(), PackItems, CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToInt(), ToLong(), while(), RobotTemplateEditorRepository(), ToIntArray(), LoadAllAsync() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, TransactionScope(), DbQueryFactory(), Query(), CreateTransaction(), CreateTransactionAsync(), Perpetuum.Data (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, SetDeconstructionRight(), OnUpdate(), IsDeconstructAllowed(), JoinChannel(), Kill(), foreach(), OnEnterZone() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, foreach(), if(), RefreshBeam(), SpawnRelic(), DoGetRelicListDictionary(), AddRelicToZone(), while() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Perpetuum.Services.MarketEngine, CleanUp(), if(), MarketCleanUpService(), foreach(), Update() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, catch(), TcpConnection(), OnReceived(), OnProcessReceivedRawData(), Receive(), if(), OnHandleSocketException() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Perpetuum, if(), return(), Profiler, ExecutionTimeOf(), action() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnAddMemberClick(), if(), EquipmentSetsView(), InitializeComponent() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Close(), catch(), OnLogoutClick(), OnOpenSettingsClick(), MainWindow(), OnCommitClick() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnReloadClick(), OnNewEntityClick(), OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestMissionLocation(), PickClosestTerminalForProduction(), if(), foreach(), GenerateFakeInfoForFetch(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoByChoosenPosition() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): Layer.cs, CopyAreaToByteArray(), CopyFromStreamToArea(), fixed(), if(), Perpetuum.Zones.Terrains, SetValue(), SetArea() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, UpdateProperty(), SetupEffect(), ShieldGeneratorModule(), switch() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, CanApplyEffect(), OnError(), OnApplyingEffect(), if() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, LoadAll(), foreach(), if(), HandleRequest(), ToDictionary(), ZoneSector (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFacilityInfo(), catch(), GetSlotExtensionBonus(), RealMaxSlotsPerCharacter(), GetTimeExtensionBonus(), InsuranceQuery(), Perpetuum.Services.ProductionEngine.Facilities (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), TradeAccept(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), if(), lock() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, CombatAI(), if(), BuildPath(), while(), SetLockForHostile(), SetPrimaryUpdateDelay(), UpdatePrimaryTarget() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), IsWallConditionsMatch(), IsWallAmountMatch(), PlantSeedDeployer(), PutPlantOrThrow(), if(), for() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), SocialConfirmPendingFriendRequest, if(), PerpetuumException(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, if(), Ice(), Perpetuum.Services.MarketEngine, PerpetuumException(), SparkActivator(), ExtensionPointActivator() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckState(), CheckMessage(), CheckReinforcements(), FindSpawnPosition(), GetActiveReinforcments(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, DrawEnvironmentForDecor(), ZoneExtensions, Perpetuum.Zones, DrawEnvironmentByDefinitionAndPosition(), CleanBlockingByDefinition(), BlockingInfo(), DrawBlockingByDefinition() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Perpetuum.Services.MissionEngine.Missions, foreach(), GetRunningMissionsSql(), LoadZoneTargets(), Init(), CreateFromRecord(), ToString() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, Perpetuum.AdminTool.Templates, RobotTemplateRow(), RobotTemplateSnapshot, RefreshOriginalFromCurrent(), OnPropertyChanged(), ApplySnapshot() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, foreach(), Bit(), Describe(), AttributeFlagsCatalog(), if(), Perpetuum.AdminTool.Entities (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, Insert(), Update(), GetAll(), DeleteByID() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, FileLogger(), Factory(), catch(), if(), Perpetuum.Log.Loggers, foreach() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), HandleRequest(), UnpackItems, CheckFieldTerminalRange(), Perpetuum.RequestHandlers (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, Perpetuum.Groups.Corporations, TakeOverCeoRole(), SendVolunteerStatusToMembers(), GetExpiredVolunteers(), ClearVolunteer(), AddVolunteer() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, IsCategoryMatch(), ActivityTypeOption(), foreach(), if(), catch(), BuildMaterialLists(), ScoringModeOption() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, RemoveModPropertyRow(), RemoveAggModRow(), LoadFromClone(), Initialize(), AddModPropertyRow() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, ExtensionPickItem(), AddRow(), LoadFromClone(), HasDuplicates(), RemoveRow(), Initialize() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), Sender(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), GetFittingPresetRepository(), CharacterFittingPresetRepository() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.20
Nodes (10): Item.cs, UpdateAllProperties(), Unstack(), CanStackTo(), if(), AddPropertiesToDictionary(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, AddProperty(), AcceptVisitor(), UnitVisibility(), OnError(), OnAction(), ModifyValueByReactorRadiation(), GetDamageBuilder() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, return(), IsActive(), GetDecalibratedEfficiencies(), LoadByProductionId(), ProductionLine(), if(), CalculateDecalibrationPenalty() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Perpetuum.Zones.Eggs, if(), OnSummonSuccess(), IsHostileFor(), foreach(), Initialize() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, OnSpawned(), OnFlockAllMembersDead(), OnFlockAdded(), foreach(), RemoveFlock(), ToString(), ResetDynamicDespawnTimer() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, if(), using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketModifyOrder(), catch() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), Perpetuum.Zones.Effects, CorporationEffect, OnTick(), if(), OnRemoved() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, GetFinishedPeriodicMissions(), GetFinishedAndLastMissions(), FinishedMissionsClearCache(), AddToFinishedMissions(), ResetFinishedMissionsOnServer(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, WriteLock(), Write(), Read(), Dispose(), Perpetuum.Threading, if() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, lock(), Crypt(), Decrypt(), for(), Encrypt(), Rc4() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Get(), Delete(), IReadOnlyRepository, Perpetuum, IRepository, Update() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, if(), GetAll(), CreateTeleportDescriptionFromRecord(), TeleportDescriptionRepository(), Insert(), Perpetuum.Zones.Teleporting (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonCharacterPoints, Season, SeasonActivityRate, Perpetuum.Services.Seasons, SeasonTier, SeasonPackageItem (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), CreateFromDataRecord(), Traverse(), GetHashCode(), Perpetuum.Services.TechTree, ToString(), ToDictionary() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), foreach(), MissionBonusCollector, Perpetuum.Services.MissionEngine.MissionBonusObjects, AddBonus(), GetBonusWithConditions() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, Perpetuum.Services.ProductionEngine, IsItemResearchable(), GetProductionDuration(), GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), GetOriginalDefinitionFromPrototype(), GetProductionPriceModifier() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, ZoneTicket(), GetCharacterFromEncryptedTicket(), using(), Perpetuum.Zones, TryDecrypt(), if() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, Perpetuum.Data, CommandText(), ExecuteSingleRow(), ExecuteNonQuery(), DbConnectionFactory(), SetParameters(), return() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Perpetuum.Zones.Scanning.Scanners, CalculateTime(), if(), GetRandomModifier(), foreach(), BuildReinforcePacket() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), if(), ToPosition(), Position(), Point(), SqrDistance(), foreach() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), GetAmmo(), InitAmmo(), Perpetuum.Modules, UnequipAmmoToContainer(), ConsumeAmmo(), ClearChildren() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, IsHostileFor(), foreach(), catch(), OnUpdate(), using(), Save(), SetTurretType() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ExtractWithinRange(), SetOnlineStatus(), OnInsertToDb(), OnUpdateToDb(), OnLoadFromDb(), Perpetuum.Zones.PBS.EnergyWell, PBSActiveObjectAction() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), RemoveMember(), Flock(), if(), Log(), LootGenerator(), OnNpcCreated() (+2 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), IsActivePresence(), SetActivePresence(), NpcReinforcementWave(), ReferenceEquals(), Perpetuum.Zones.NpcSystem.Reinforcements (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), Perpetuum.Containers, PublicContainer, if(), GetOrThrow(), CreateWithRandomEID() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): Gate.cs, UseGateWithCharacter(), Gate(), OpenOrClose(), for(), HasAccess(), if(), DeleteAndCleanUp() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterPatrolAI(), if(), Enter(), Update(), ToHunterApproachAI() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnUpdate(), CheckDeploymentAndThrow(), GetTargetUnits(), ApplyEffect(), foreach(), OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), RawSqlChange(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges(), BuildDelete() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), OnMineralScanned(), Visit(), Perpetuum.Zones.Scanning.Scanners, if(), foreach() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, CheckItemEnablerExtensions(), CheckExtensions(), Check(), ItemEnablerExtensionChecker(), if() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), if(), SimulateFitting(), PowerGridProperty(), DecayChanceProperty(), CalculateValue(), CpuProperty() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, CreateRelicLootFromRecord(), GenerateLoot(), GetRelicLoots(), RelicLootReader, Perpetuum.Services.Relics, HasValidLoots(), IRelicLoot (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, IHaveStandingLimit, ToString(), IStandingController, Perpetuum.Zones.PBS, PBSStandingController(), AddStandingInfoToDictonary() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, ClearConcreteCircle(), Perpetuum.Zones.Terrains, SetConcreteCircle(), ClearPlantsCircle(), foreach(), CreateGarden(), SetTerrafomProtectionCircle() (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, IsActivePresence(), DeactivatePresence(), ToString(), SapAttackerPresence(), SetActivePresence(), ReferenceEquals() (+1 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), Perpetuum.AdminTool.NewItem, RawSqlChange(), foreach(), Build(), AppendEntityInsert() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, return(), foreach(), CalculateBufferOffset(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, GenerateArtifactInfo(), ArtifactInfo(), DynamicArtifactInfo(), NonPersistentArtifactInfo(), ToString(), Perpetuum.Zones.Artifacts (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), Update(), IntervalTimer(), if(), action(), Perpetuum.Timers (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetExtensions(), GetRobotComponentExtensionBonus(), GetAllSparkExtensions(), GetAllSchoolExtensions(), GetAllMajorExtensions(), foreach() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Perpetuum.Services.Relay, catch(), EnqueueAccount(), foreach(), Update(), Start(), Stop() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, Perpetuum.AdminTool.Editing, BuildInsert(), BuildDelete(), if(), foreach(), ComputeBulkChanges() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Perpetuum.Accounting.Characters, CachedCharacterProfileRepository(), GetAll(), GetAllByAccount(), Get(), NotImplementedException() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllDefaultCorporationEid(), GetAllianceEidByRace(), GetAllianceEidByPostFix(), LoadAllianceInfo(), IsCorporationDefault(), if(), SelectOpposingAlliance() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, WriteLog(), TryGetNode(), RunAction(), AddNode(), if(), foreach(), GetNodesByArea() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CreateReportData(), CombatLogSaver(), if(), Save(), Perpetuum.Zones.CombatLogs, SaveParticipantsToDb() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), SeasonsViewModel(), Perpetuum.AdminTool.ViewModels, OnIsInDetailChanged(), if(), foreach(), BackToList() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetResearchLevel(), IsMatchingWithItem(), GetResearchLevelByDefinition(), if(), GetCalibrationDefaults(), ResearchKit() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), GetProperties(), if(), OnAction(), Perpetuum.Modules.EffectModules, EccmModule() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, if(), Perpetuum.Services.Trading, GetTrade(), ClearTrade(), lock() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, IZoneEnterQueueService, GetQueueInfoDictionary(), EnqueuePlayer(), RemovePlayer(), SendReplyCommand(), LoadPlayerAndSendReply() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): Mission.cs, Mission(), if(), GenerateMissionFromRecord(), LoadIssuer(), GetSlimInfo(), InitIssuer(), ArgumentOutOfRangeException() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Start(), GetBonus(), GetTimeRemained(), SetEvent(), EndEvent(), Perpetuum.Services.EventServices, Stop() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, if(), Perpetuum.Bootstrapper.Modules, LoggersModule, Load(), LoggerCache(), ChannelLogger() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, Start(), switch(), LockEventHandler(), Update(), Lock(), Cancel() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneMiningAmount(), Initialize(), ModifyDroneDamage(), AcceptVisitor(), ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), Perpetuum.Items.Ammos (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, Perpetuum.AdminTool.Seasons, SeasonSnapshot, SeasonRow(), RefreshOriginalFromCurrent(), if(), ApplySnapshot() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, SupportAI(), UpdateMovement(), while(), BuildPath(), EnsureLock(), foreach(), RunSupportModules() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, GetRelicListDictionary(), ForceSpawnRelicAt(), Stop(), Start(), Perpetuum.Services.Relics, Update() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), SetFriendSocialState(), RemoveFriend(), GetFriends(), Perpetuum.Services.Social, ICharacterSocial (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, catch(), ToSha1(), if(), Perpetuum.AdminTool.Data, AuthOutcome, AuthenticateAsync() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, DirectMessenger(), ChatEcho(), if(), NpcChatEcho(), HandleMessage(), Perpetuum.Services.EventServices (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, WriteRegistersToDb(), PBSRegGetEidsByRegisteredCharacter(), GetRegisteredMembers(), DeleteRegisteredMembers(), ClearMembersFromSql() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, ActiveEnergyState(), if(), WarmUpEnergyState(), RefreshAll(), PBSHighwayNode(), foreach(), EnergyStateFactory() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, Perpetuum.Robots.Fitting, CreateFrom(), FittingPreset(), if(), ModuleInfo(), ToGenxyString() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnReloadClick(), Perpetuum.AdminTool.Views, OnLoaded(), SeasonsView(), RequestBack(), InitializeComponent() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, WriteSessionToSql(), Factory(), foreach(), AddMember(), ReprocessSession(), GetQueryDictionary() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetupMessageSender(), SetData(), WithError(), ToCharacters(), ToCorporation(), SetCommand(), if() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), Perpetuum.Zones.Artifacts.Scanners, SpawnNpcs(), ArtifactScanner(), CreateLoots(), if() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, UpdateProperty(), switch(), ApplyEffectModifiers(), Perpetuum.Modules.Weapons, CheckAccuracy(), GetDamageBuilder(), CalculateValue() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), Perpetuum.RequestHandlers, using(), HandleRequest(), GetTargetContainer(), CreateItemRequestHandler() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, SetData(), Create(), if(), PerpetuumException(), Perpetuum, foreach() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), LoadAsync(), Perpetuum.AdminTool.ViewModels, foreach(), catch(), AutoMarketConfigViewModel() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, while(), InternalCreatePortMapAsync(), DeletePortMapAsync(), NotSupportedException(), MappingException(), if(), CreatePortMapListen() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, Perpetuum.Services.TechTree, GetAll(), if(), CreateLogEventFromRecord(), GetLogEventRecords(), WriteLog() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), foreach(), for(), if(), Redeem(), GoodiePackHandler(), CreateFromRecord() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSRepairEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSResearchLabEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, catch(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSMakeConnection, if() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, using(), ZonePBSFixOrphaned, Perpetuum.RequestHandlers.Zone, if(), foreach(), catch() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, if(), CheckExtensionLevelAndThrowIfFailed() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, foreach(), ContentInvariantTests, Every_documented_content_invariant_holds(), Perpetuum.Tests.Integration.Content, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Invariant(), if() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), ToDictionary(), ToString(), IsEmpty(), FromDictionary(), GetHashCode(), FromObject() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, Open.Nat.Utils, UnicastAddresses(), IPAddressesProvider, DnsAddresses(), IPAddresses(), GatewayAddresses() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, if(), AcceptVisitor(), GetDebugInfo(), PBSCoreTransmitter(), PBSActiveObjectAction() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, Perpetuum.Zones.Effects, ToString(), OnRemoved(), AuraEffect, foreach(), GetTargets(), EffectTargetSelector() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, foreach(), HasDuplicateFields(), AddRow(), Perpetuum.AdminTool.NewItem, RemoveRow(), LoadFromClone() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), ToDictionary(), SetOwner(), Perpetuum.Zones.Intrusion, SaveToDb(), IntrusionSiteInfo() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, switch(), ToDictionary(), Perpetuum.Zones.CombatLogs, CombatSummary(), Factory(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, BuildPacket(), OnMineralScanned(), foreach(), if(), Visit() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, HandleRequest(), GetTeleport(), GetTeleportDescription(), CreateTeleportStrategy(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), using() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, EntityDynamicProperties, Contains(), Clear(), return(), ToGenxyString(), Set(), Perpetuum.EntityFramework (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, if(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer(), using(), TransportAssignment(), catch(), AdministerDelivery() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, if(), Update(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Enter() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, return(), Perpetuum.Zones.Scanning.Results, ToDictionary(), ToScanResult(), if(), Create() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, foreach(), RareMaterialInfo(), Perpetuum.Zones.Terrains.Materials, RareMaterialHandler(), if(), GenerateRareMaterials() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.22
Nodes (9): LandMine.cs, OnUpdate(), LandMine, UpdateUnitVisibility(), OnUnitsFound(), Perpetuum.Zones.LandMines, GetNoticedUnits(), AcceptVisitor() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, ClearAllConcrete(), Equals(), return(), HasFlags() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshTemplatesAsync(), LookupCache, RefreshEntitiesAsync(), Perpetuum.AdminTool.Common, foreach(), RefreshAllAsync() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnAction(), OnRepair(), Perpetuum.Modules, RemoteArmorRepairModule(), OnError(), AcceptVisitor() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh(), OnIsLoadingChanged(), foreach(), catch() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, ConsolidateStatistics(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, ConsolidateStatisticsAsync(), Update(), Stop(), RecalculatePricesAndRenewOrdersAsync() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, SetDespawnTime(), GetTargetUnits(), Perpetuum.Zones.FieldEffectGenerators, OnEnterZone(), foreach(), OnUpdate(), ApplyEffect() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionLiveComponent, ProductionComponent(), Perpetuum.Services.ProductionEngine, IsSkipped(), EffectiveAmount(), ToDictionary() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnPropertyChanged(), OnUnitScaleChanged(), OnPointsPerUnitChanged(), Perpetuum.AdminTool.Seasons, if(), GetEffectiveRateLabel() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, AcceptVisitor(), ToString(), CoinQuantity(), LoadIssuer(), foreach(), IsExistingIndex(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, catch(), AutoMarketViewModel(), CanRefreshNow(), LoadAsync(), OnIsRefreshingChanged(), RefreshNow() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, GetHashCode(), if(), EffectToken(), Equals(), ToString(), Perpetuum.Zones.Effects (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, CreateSuccessBeam(), AcceptVisitor(), CreateInteractionBeam(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, if() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), Discard(), AddStat(), EntityDetailViewModel(), EnqueueDelete(), Save(), RemoveSelectedStat() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, Perpetuum.Services.ItemShop, GetEntry(), IsInOperationRange(), ItemShopEntry(), EntriesToDictionary(), foreach(), Buy() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, Perpetuum.Services.MissionEngine, IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel(), IsMissionRunningWithThisCategory(), CheckTutorialMissions(), GetConfigMissionsByCategoryAndLevel(), IsConfigMissionAvailable() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnError(), NotImplementedException(), IEventProcessor, OnCompleted(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, InitializeComponent(), if(), CategoryFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnOkClick(), OnDoubleClick() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBanAll(), UnBan(), Ban(), IsBanned(), GetBannedCharacters(), ChannelBanRepository (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, Perpetuum.RequestHandlers.Markets, switch(), using(), if(), foreach(), HandleRequest() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), SimpleSwitch, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), CanUseAndCheckError() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, PlayerDeathLogger(), WriteLogEventToDb(), Write(), NpcDeathLogEvent, GetHistory(), if() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, foreach(), ContainerFinder(), ContainerMover, HandleRequest(), if(), using() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Perpetuum.Services.Channels, Update(), Insert(), Delete(), Channel(), ChannelRepository() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, if(), CalculateValue(), SetValue(), OnPropertyChanged(), Update(), OnPropertyChanging(), NullProperty() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, ReverseTensionedEaseInEaseOut(), TensionedEaseInEaseOut(), DistanceFalloff(), DistanceFromLineSegment(), DirectionToVector(), Perpetuum, Vector2() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, CharacterWallet(), GetBalance(), OnCommited(), Perpetuum.Accounting.Characters, switch(), SetBalance() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), if(), BuildDelete(), BuildInsert(), foreach(), ComputeBulkChanges() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, WriteLog(), if(), while(), UpdateMovement(), PruneInactiveHostiles(), foreach(), BuildPath() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, Perpetuum.Zones, if(), SaveBitmapHelper(), CreatePassableBitmap(), SaveBitmap(), Bitmap() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiersDictionary(), GetEffectInfo(), Perpetuum.Zones.Effects, GetEffectInfosDictionary(), GetEffectDefaultModifiers(), foreach() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, OnStandingUpdated(), StandingHandler(), SetStanding(), if(), StandingsHolder(), SendStandingDataChangedToHosts(), GetOrAddStandingHolder() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Ban(), IChannelBanRepository, IsBanned(), Perpetuum.Services.Channels, GetBannedCharacters(), UnBan() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), foreach(), GetApplications(), GetCorporationApplications(), Perpetuum.Groups.Corporations.Applications, GetApplicationsByCharacter() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, MembersCount(), foreach(), GetMembers(), GetFlockOrThrow(), GetFlock(), Perpetuum.Zones.NpcSystem.Flocks (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitVisibilityUpdated(), OnUnitEffectChanged(), OnUnitLockStateChanged(), UpdateUnitVisibility(), switch(), UpdatePlayerVisibility(), SelectOptimalLockTargetFor() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, Perpetuum.AdminTool.Editing, foreach(), RawSqlChange(), if(), BuildInsert(), BuildDelete() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), Get(), CreateRobotTemplateRelationFromRecord(), foreach(), RobotTemplateRelations(), Perpetuum.Items.Templates (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, if(), foreach(), ArgumentOutOfRangeException(), Load(), Perpetuum.Bootstrapper.Modules, TerrainsModule (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, TransactionLogEventBuilder, SetInvolvedCharacter(), SetTransactionType(), SetCreditBalance(), Build(), Perpetuum.Common.Loggers.Transaction, SetCharacter() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Update(), Stop(), while(), if(), catch(), AsyncProcess() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, InsertMember(), IGangRepository, DeleteMember(), GetGangIDByMember(), UpdateLeader(), UpdateMemberRole() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, Prepare(), DoTerraform(), AcceptVisitor(), if(), FillBufferWithCurrentAltitude(), VisitTerraformingOperation(), return() (+1 more)

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, GetAnyInfoDictionary(), Get(), FlushCache(), ToDictionary(), RemoveFromCache(), Perpetuum.Groups.Corporations, LoadCorporateInfo()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, Perpetuum.Modules, if(), RemoteControlledDrillerModule(), OnAction(), AcceptVisitor(), DoExtractMinerals()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, IncrementPlayerScore(), Perpetuum.Zones.Intrusion, OnModuleUse(), AppendPlayerTopScoresToPacket(), ActiveHackingSAP(), AppendTopScoresToPacket()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, GrowSpawnState(), for(), NPCBaseGrowthState(), if(), NPCBaseSpawnState(), OnSpawned(), GrowthState()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, ToDictionary(), if(), ExtensionBonus(), Equals(), GetHashCode()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, ReloadItems(), RobotInventory, SendUpdateToOwnerAsync(), RelocateItem(), Perpetuum.Robots, AddItem(), AcceptVisitor()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), if(), MissionSpotStat(), MissionSpot(), GetRandomPointSpotsFromTargets(), GetTerminalPositionsFromZone()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, PerpetuumException(), LoadAllConfig(), Update(), Get(), foreach(), Insert()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, RandomPassablePositionFinder(), Perpetuum.Zones.Finders.PositionFinders, while(), if(), FindPositionWithinIsland(), Find()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, Generate(), GetInfos(), ILootGenerator, Perpetuum.Services.Looting, ISplittableLootGenerator, GetGenerators()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, if(), PayOut(), InsurancePayOut(), Perpetuum.Services.Insurance, ToString(), InsuranceDescription

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), IsInsured(), return(), SendInsuranceListToCharacter(), DeleteAndInform(), DeleteInsurance(), if()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), Insert(), Perpetuum.Services.Channels, IChannelRepository, Update()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), return(), Perpetuum.Services.EventServices, DiscordPinStateRepository, if()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), ResetTimer(), if(), InitComponents(), foreach(), CheckEnergySystemAndThrowIfFailed(), GetRobotComponent()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, BasicPanelViewModel(), LoadFromClone(), OnCategoryFlagsChanged(), SuggestDescriptionToken(), SuggestName(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, AddProperty(), CreateAndConfigureRcu(), if(), SupportRemoteControllerModule()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), catch(), foreach(), Perpetuum.Accounting, Start(), Stop(), using()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules, TargetPainterModule(), SetupEffect(), if()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.25
Nodes (8): Mapping.cs, Open.Nat, ShoundRenew(), switch(), ToString(), GetHashCode(), Equals(), IsExpired()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, ModuleActivator(), if(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, Visit(), Update()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, ProduceDirection(), return(), SimpleTileTerraformingOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, if()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, DeliveryHelper(), AddKeys(), if(), Perpetuum.Services.MissionEngine.MissionTargets, EnqueueProgressInfo(), Factory()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired(), Update(), GetPresences(), Factory(), LoadAll()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), RoamingPresence(), Log(), IRoamingPresence, OnSpawned()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, GenerateMineralNode(), Execute(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, VisitMineralLayer(), if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), TeleportToAnotherZone(), if(), Perpetuum.Zones.Teleporting.Strategies, Factory()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, PartRef(), ExportAsync(), ParsePartIds(), var(), Perpetuum.AdminTool.Export, return(), while()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), return(), Perpetuum.Services.ProductionEngine.Facilities, foreach(), GetAdditiveComponent(), GetMaterialExtensionBonus(), GetFacilityInfo()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, RampSample, PerpetuumException(), ZoneDrawRamp, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), MixValues()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Compute(), EquipmentSetBonusCalculator(), if(), Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult(), foreach()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, if(), DequeueAccountInfo(), while(), LoginQueueService(), SignInInfo(), SendQueueInfoToWaitingClients(), lock()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), if(), AddLanguageWindow()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants, LoadPlantRulesWithOverrides(), PlantRuleLoader(), LoadRuleByName(), if()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, Perpetuum.AdminTool.Npc, FlockRow(), FlockSnapshot, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, GangSetLeader(), PerpetuumException(), using(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), Perpetuum.RequestHandlers.Zone, ZonePlaceWall, if(), for(), HandleRequest()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, AddProperty(), SetupEffect(), Perpetuum.Modules, IndustrialRemoteControllerModule(), if(), CreateAndConfigureRcu()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), RenewMapping(), RenewMappings(), foreach(), CreatePortMapAsync(), catch(), DeletePortMapAsync()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Disconnect(), Receive(), Send(), TcpConnectionEventHandler(), ITcpConnection, Perpetuum.Network

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, var(), TestAsync(), Save(), ConnectionSettingsViewModel(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnReloadClick(), InitializeComponent(), OnAddClick(), while(), RobotTemplateRelationsView(), Perpetuum.AdminTool.Views, OnSaveClick()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, BlurTerraformingOperation(), AcceptVisitor(), if(), foreach()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): Effect.cs, EffectFactory(), EffectEventHandler(), AppendToStream(), ApplyTo(), Update(), Perpetuum.Zones.Effects, OnTick()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, if(), Factory(), TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies, DoTeleportAsync(), catch()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, EffectBuilder(), Build(), WithDuration(), WithPropertyModifier(), if(), WithOwner(), foreach()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), Perpetuum.Zones.Teleporting, TeleportDescription, GetRandomTargetPosition(), if(), IsValid()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, catch(), AcceptSocketCallback(), Perpetuum.Network, ListenerHelper(), if(), Start()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, GangSetRole(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), HandleRequest()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, PerpetuumException(), Perpetuum.RequestHandlers.Gangs, using(), if(), GangLeave(), HandleRequest()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, ApplySnapshot(), NpcLootSnapshot, NpcLootRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot, CreateNew()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Perpetuum.Threading.Process, AddProcess(), UpdateLoop(), Stop(), while(), RemoveProcess(), Start()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, foreach(), Perpetuum.EntityFramework, LoadOrThrow(), DeleteTreeButNotRoot(), DeleteTree(), ForceUpdate()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Perpetuum.Timers, TimeKeeper(), SetStart(), Update(), Start(), Reset()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Start(), Stop(), Update(), Perpetuum.Threading.Process, AnonymousProcess(), Create()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, TakeDamage(), while(), foreach(), CalculateAbsorbedDamage(), CalculateKersValue(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), Perpetuum.AdminTool.Npc, PresenceLoad, PresenceRepository()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, if(), AddSetThresholdViewModel(), foreach(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithFalloff(), WithDamage(), if(), WithAttacker(), WithExplosionRadius()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, if(), foreach(), AddAutoMarketItemViewModel(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, MatchesFilter()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), MissionLogList, HandleRequest(), GetMissionLog(), if()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, catch(), AcceptVisitor(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), CreateInteractionBeam()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, SpeedMaxProperty(), IsRelated(), switch(), Perpetuum.Units.ItemProperties, CalculateValue(), if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, AcceptVisitor(), PickRandomItem(), Perpetuum.Items, WeightInfo(), LotteryItem(), if()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, using(), if(), HandleRequest()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), var(), RefreshAsync(), EconomyNicFlowViewModel(), CanRefresh(), catch(), Perpetuum.AdminTool.ViewModels

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, GetXmlDocument(), MappingException(), foreach(), Open.Nat.Upnp, BuildMessageBody(), BuildHttpWebRequest(), catch()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, using(), SparkSetDefault(), if(), Perpetuum.RequestHandlers.Sparks, foreach(), HandleRequest()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, catch(), AutoMarketRawMaterialsViewModel(), CanRefresh(), OnIsLoadingChanged(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, foreach()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetArea(), Perpetuum.Zones.Terrains, ILayer, SetValue(), GetArea(), GetValue()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, for(), action(), default(), while(), return(), IsNullOrEmpty(), Perpetuum

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), if(), Stop(), SessionManager(), Add(), GetByAccount(), GetByCharacter()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), Use(), MissionSwitch(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, HandleRequest(), TradeBegin(), if(), catch(), CheckTradersAndThrowIfFailed()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), ToString(), LootItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), InterzonePresenceConfigReader, GetAll(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), TechTreeService(), Perpetuum.Services.TechTree, GetUnlockedNodes(), AddInfoToDictionary(), GetInfo()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), NpcSafeSpawnPointsRepository()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Perpetuum.Zones.Terrains.Materials.Minerals, Update(), Insert(), GetAll(), Delete(), IMineralNodeRepository

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, CreateUnit(), catch(), if(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), ZoneUnitReader()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): Transactional.cs, GetValue(), Commit(), Prepare(), Rollback(), SetValue(), Transactional, Perpetuum.Data

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), foreach(), Perpetuum.AdminTool.Entities, Describe(), CategoryFlagsCatalog(), Entry()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadConfigAsync(), EconomyInsuranceRepository(), while(), RecalculateAsync(), Perpetuum.AdminTool.Economy, LoadPricesAsync()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsZero(), IsInRange(), Mix(), return(), IsApproximatelyEqual(), Clamp(), if()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, CombatDroneAI(), BuildPath(), UpdatePrimaryTarget(), while(), SetLock(), SetPrimaryUpdateDelay(), if()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, TimeTracker(), ToString(), Update(), Reset(), Perpetuum.Timers, Extend()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, ChatLoggerFactory(), ChatLogEvent(), ChatLogFormatter, Format(), LogMessage(), Perpetuum.Common.Loggers

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), switch(), IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), Perpetuum

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Equals(), Perpetuum.Zones.Locking.Locks, if(), AcceptVisitor(), ToString()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, HandleRequest(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), using(), if()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), KioskSubmitItem, using(), HandleRequest(), if()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Format(), Log(), Perpetuum.Services.MarketEngine, LogEventFormatter(), MarketTaxChangeLogger(), GetHistory()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Perpetuum.Collections, while(), PriorityQueue(), TryDequeue(), if(), Enqueue()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, GetAllActivePresences(), GetActivePresence(), INpcPresences, Perpetuum.Zones.NpcSystem, HasActivePresence(), GetNextPresence()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, catch(), AddVolunteer(), TakeOverCeoRole(), GetVolunteer(), using(), Perpetuum.Groups.Corporations, ClearVolunteer()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, NotImplementedException(), Perpetuum.Groups.Corporations, Insert(), Update(), Get(), CreateVolunteerCEOFromRecord(), Delete()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, GangDelete(), Perpetuum.RequestHandlers.Gangs, if(), using(), PerpetuumException(), HandleRequest()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, Perpetuum.AdminTool.Npc, PresenceRow(), RefreshOriginalFromCurrent(), PresenceSnapshot, ApplySnapshot(), CreateNew()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, DockAll(), catch(), Perpetuum.RequestHandlers, HandleRequest(), using(), foreach()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, GetServerPosition(), ToDictionary(), FindQuaternionRotationAndMirror(), DecorDescription, FindQuaternionRotation(), GetHomogeneousPosition()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, if(), AddSetThresholdWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager, Remove(), Update(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GenerateArtifacts(), FindArtifactPosition(), foreach(), GetNextArtifactType(), Perpetuum.Zones.Artifacts.Generators, while(), HasArtifacts()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, foreach(), Empty(), ArgumentException(), Perpetuum.Tests.Fakes.Data, if(), FromRows()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), TryInvokeStrategy(), TargetRichestTile(), GetStrategy(), IndustrialTargetSelectionStrategy(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AcceptVisitor(), SetupEffect(), Perpetuum.Modules.EffectModules, if(), TargetBlinderModule(), AddProperty()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), Perpetuum.Groups.Corporations, OnCommited(), GetBalance(), CorporationWallet(), OnBalanceUpdating()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, if(), DoDecay(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, OutpostDecay(), OnUpdate()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), foreach(), InterzonePresenceManager()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Enter(), RepathToTarget(), Update(), if(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterSelfDestructAI()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsMineral(), PayAsArtifact(), PayReward(), PayQuantityAndReward(), Log(), if(), MissionTargetRewardCalculator()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, foreach(), using(), Perpetuum.RequestHandlers, ReturnCorporationOwnderItems(), HandleRequest(), if()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, GangKick(), if(), Perpetuum.RequestHandlers.Gangs, using(), PerpetuumException(), HandleRequest()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DamageTakenEventArgs, CombatEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors, KillingBlowEventArgs, DemobilizerEventArgs

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationVoteCast, if()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, AddResearchCost(), AddEnablerExtension(), AddTechTreeRow(), Perpetuum.AdminTool.NewItem, var(), Initialize(), LoadFromClone()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Perpetuum.Robots.EquipmentSets, Update(), SetBonusEffectApplicator, ApplySetEffect(), if(), foreach()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, foreach(), AddPresenceRowWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), Perpetuum.Services.ItemShop, CreateTMCoin(), CreateASICoin(), AddInfoToDictionary(), RemoveFromContainer(), if()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, Factory(), CorporationLogger(), SetMemberRole(), WriteLogEventToDb(), GetHistory(), Perpetuum.Groups.Corporations.Loggers

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), CorporationRentHangar(), if()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, if(), Remove(), Clear(), CharacterExtensions(), Get()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Perpetuum.Containers.SystemContainers, return(), Trashcan, MoveToTrash(), Get(), IsItemTrashed()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, BuildScanResultPacket(), foreach(), ScanItems(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), UnitScannerModule, if()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, switch(), if(), VisitTeleport(), VisitMobileTeleport(), TeleportUse(), ValidatePlayer(), TeleportPlayerValidator()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, SelectRandomDirection(), Start(), Update(), RandomMovement(), Perpetuum.Zones.Movements, if()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnEnterZone(), AddLock(), AcceptVisitor(), OnUnitTileChanged(), Perpetuum.Zones.NpcSystem, OnUpdate(), OnUnitEffectChanged()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ToString(), WithRole(), HasRole(), ChannelMember(), Perpetuum.Services.Channels

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, MineralScanResult(), ToString(), ToPacket(), ToDictionary(), ToItem(), Perpetuum.Zones.Scanning.Results

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), LoadItemAndResearchKit(), PerpetuumException(), return(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), EndResearch()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, FittingPresetApply(), Perpetuum.RequestHandlers.FittingPreset, using(), if(), foreach(), HandleRequest()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), OnIsLoadingChanged()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, CalculateValue(), OptimalRangeProperty(), if(), Perpetuum.Modules.ModuleProperties, AddEffectModifier(), ApplyEffectModifiers()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, if(), TrainingDockingBase(), return(), AcceptVisitor(), GetTrainingCorporation()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, SaveToDb(), in(), and(), ClearLog(), ContainerLogEntry, LogsToDictionary()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, Invoke(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, SetTargetPosition_ConfigTarget(), PerpetuumException(), switch(), ResetMyDictionary(), CheckTargetConsistency(), if(), Log()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, return(), Perpetuum.Containers.SystemContainers, if(), SystemContainer(), AcceptVisitor(), GetByName()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Add(), ISafeSpawnPointsRepository, Update(), GetAll(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, LockVisitor, ILockVisitor, VisitUnitLock(), VisitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, foreach(), CalculateValue(), UnitProperty(), Perpetuum.Units, IsRelated(), if()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, using(), Perpetuum.RequestHandlers.TechTree, TechTreeDonate(), foreach(), if(), HandleRequest()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, foreach(), ExtensionRevert, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), if()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), foreach(), AddFlockRowWindow()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, if(), AddSetMemberWindow(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckContainerType(), StackItems, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), HandleRequest(), CorporationVolunteerForCeo(), if()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), Perpetuum.RequestHandlers, if(), RedeemableItemRedeem(), foreach(), HandleRequest()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, Perpetuum.Services.Sparks, ToDictionary(), SetRelatedExtensions(), Spark, DeleteRelatedExtensions(), foreach()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GangEffect, OnTick(), if(), Perpetuum.Zones.Effects, OnRemoved(), GetTargets()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceConfigurationReader, GetAll(), if(), Get(), CreatePresenceConfigurationFromRecord()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, IsRobotAllowed(), return(), InitModules(), if(), ChangeModule(), EquipModule(), foreach()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, SessionCountWriter(), Perpetuum.Services.Sessions, Update(), Stop(), WriteSessionCountToDb(), Start()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendPacket(), SendStartProgressBar(), ToCharacters(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetAll(), foreach(), IMobileTeleportToZoneMap, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetDestinationZones()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, catch(), AutoMarketTradeListViewModel(), AddItem(), Remove(), QueueSave(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAllByAccount(), GetAll(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, Get()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, HunterDroneAI(), ToHunterRetreatAI(), ToHunterApproachAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), SendReplyCommand(), OnQueueChanged(), while(), lock(), LoadPlayerAndSendReply(), if()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, GetAngle(), for(), IsInRange(), Perpetuum, LineTo(), if()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, BlockingInfo(), Equals(), SetFlags(), Perpetuum.Zones.Terrains, return(), HasFlags()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, foreach(), for(), Init(), PBSHighwayHandler(), ProcessStuff(), ProcessEnquedAreas(), if()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), Visit(), using(), Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner(), BuildScanArtifactResultPacket()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Cancel(), LoginViewModel(), Perpetuum.AdminTool.ViewModels, OpenSettings(), switch(), LoginAsync()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), PerpetuumException(), Visit(), if(), MissionLocation()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, InitItems(), foreach(), EntitiesModule, NamedParameter(), Perpetuum.Bootstrapper.Modules, Load()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnSaveClick(), OnAddClick(), NpcLootView(), InitializeComponent(), OnReloadClick()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, NpcsModule, switch(), return(), if(), Load()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, ToDictionary(), PlantPhase, Perpetuum.Zones.Terrains.Materials.Plants, while(), IsBlocking(), GetNextState(), if()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostByED(), ProductionCost, IProductionCostReader, ProductionCostReader(), Perpetuum.Services.ProductionEngine, GetProductionCostModByED()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToDictionary(), SetComponentsFromRunningTargets(), ToString(), SetTargetDefinition(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateFromRecord(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), NpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, ActivityEvent(), HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Markets, MarketBuyItem()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, ResetLineOfSight(), UnitVisibility(), if(), ExpiringLosHolder(), GetLineOfSight()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, OnFinishOrNextClick(), Perpetuum.AdminTool.Views, SeasonWizardWindow(), InitializeComponent(), if(), Close()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), Sender(), HandleRequest(), if()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator(), while(), if(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, GenerateNoise(), foreach()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, MissionStartForRequest(), AdminMissionStartByRequest(), StartMission(), using(), StartAsync(), while()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, if()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), if(), MissionHandler(), SignalParticipationAsync(), foreach()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, ToString(), if(), foreach(), Command(), CheckArguments()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, Update(), TimerAction(), _action(), CreateWithRandom(), if()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), if(), AttributeFlagsPickerViewModel(), BitItem(), ComposeValue()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, ApplySnapshot(), RefreshOriginalFromCurrent(), RobotTemplateRelationSnapshot, RobotTemplateRelationRow(), CreateNew(), Perpetuum.AdminTool.Templates

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, foreach(), WriteRobotPrices(), Update(), Perpetuum.Services.MarketEngine, if(), MarketRobotPriceWriter()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Get(), CreateMtProductFromRecord(), if(), Perpetuum.Accounting, MtProductRepository, GetAll()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), Perpetuum.Accounting.Characters, if(), CleanUp(), CharacterCleaner(), MissionForceAbort()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, InitializeComponent(), if(), OnOkClick(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), GateSetName, if(), HandleRequest()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetupEffect(), SetRenewRequired(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), Unequip(), while(), switch()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, CheckTradersAndThrowIfFailed(), catch(), Perpetuum.RequestHandlers.Trades, TradeSetOffer(), lock(), HandleRequest()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, ToDictionary(), SetFriendSocialState(), GetFriendSocialState(), foreach(), GetFriends(), RemoveFriend(), Perpetuum.Services.Social

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, if(), GameTimeInfo(), GetDayState(), Perpetuum.Services.Daytime, FromTime(), FromCurrentTime()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, GetExtensions(), Perpetuum.Services.ExtensionService, GetRobotComponentExtensionBonus(), GetCharacterDefaultExtensions(), GetEnablerExtensions()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, if(), BuildAndAddToZone(), SAPRelic, PopRelic(), SetOutpost(), Perpetuum.Services.Relics

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), SearchForMissionOwnerAndSubmitKill(), Npc(), if(), EnqueueKill(), IsWalkable(), IsHostile()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), using(), Perpetuum.RequestHandlers.Markets, if(), foreach(), HandleRequest()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), ToDictionary(), ToString(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead(), GetRespawnTime(), GetNextSpawnTime()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, AddItem(), AcceptVisitor(), LimitedCapacityContainer, PerpetuumException(), Perpetuum.Containers, CheckCapacityAndThrowIfFailed(), GetMaximalQuantity()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), ToActiveAI(), SelectPrimaryTarget(), AttackHostile(), Enter(), Exit(), Perpetuum.Zones.NpcSystem.AI

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, if(), CalculateSlope(), Perpetuum.Zones.Terrains, SetValue(), return(), OnAltitudeUpdated(), OnAltitudeAreaUpdated()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, AttributeFlagsDescriptionConverter, Perpetuum.AdminTool.Common, ConvertBack(), if(), CategoryFlagsDescriptionConverter, Convert()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, PerpetuumException(), Undock, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, using(), if(), MineralScanResultMove, HandleRequest(), foreach()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), RobotTemplateReader, Perpetuum.Items.Templates, CreateRobotTemplateFromRecord(), GetAll(), Get()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), DisplayException(), catch(), foreach(), Perpetuum.Server, if()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AcceptVisitor(), Perpetuum.Modules.EffectModules, if(), SetupEffect(), MineDetectorModule(), AddProperty()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, AcceptVisitor(), RemoteControlledHarvesterModule(), OnAction(), if(), Perpetuum.Modules, DoHarvesting()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddKey(), Save(), TryAddLanguage(), TranslationsViewModel(), RemoveSelected(), Load(), Perpetuum.AdminTool.ViewModels

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), RemovePlayerInfo(), OnUpdate(), GetPlayersInSAPRange()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, using()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), ItemShopBuy, HandleRequest(), if()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, foreach(), CollectCoreConsumption(), OnApplyEffect(), OnPropertyChanged(), Perpetuum.Zones.PBS.EffectNodes, PBSEffectEmitter, GetTargetUnits()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, EnergyDispersionModule(), EnergyDispersionEventArgs(), AddProperty(), Perpetuum.Modules, ModifyValueByReactorRadiation(), if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, SubAmount(), Perpetuum.Common, Update(), AddAmount(), CentralBank, ICentralBank

### Community 642 - "Entity (Community 642)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), Perpetuum.AdminTool.Packages, MatchesAnyRoot(), return(), CategoryFlagsMask(), BuildFilteredList(), GetTierLabel()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifactLoots()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, GetAll(), Get(), CachedReadOnlyRepository(), Perpetuum, Remove(), NotImplementedException()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), OnCancelClick(), Perpetuum.AdminTool.Views, if(), AddAutoMarketItemWindow(), InitializeComponent()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Perpetuum.Tests.Unit, ToBool_is_true_only_above_zero(), ValueTypeExtensionsTests, Max_returns_the_higher_of_the_two(), Clamp_int_bounds_the_value(), Min_returns_the_lower_of_the_two()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, Perpetuum.Containers, return(), if(), AcceptVisitor(), Create(), InfiniteBoxContainer

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, foreach(), CommandsModule, Load(), GetCommands()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.29
Nodes (7): Trade.cs, GetItems(), Factory(), SetOffer(), SendFinishCommand(), TransferItems(), Perpetuum.Services.Trading

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, Add(), foreach(), Update(), TimerList

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDeconstruct(), ComputeAmountOnDead(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead(), GetByTargetDefinition()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, ZoneArtifactRepository(), DeleteArtifact(), values()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, MoveLayerFile(), CreateLayerPath(), CreatePath(), ReadLayerAsByteArray(), Perpetuum.IO

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), Perpetuum.Zones.Teleporting, if(), ToDictionary(), foreach()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), EnqueueHarvestLog(), Perpetuum.Zones, while(), HarvestLogEntry, Update()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), BaseGetMyItems(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, AddSafeSpawnPoint(), HandleRequest(), NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), ITeleportDescriptionRepository, Insert(), GetAll(), Perpetuum.Zones.Teleporting

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetLayerWithBitMap()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), cast(), GetAllByPresence(), FlockConfigurationRepository(), Delete(), GetAll()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), CalculateCorePerTick(), AddProperty(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), if(), SendMailStatusAsync(), using(), ExpiringPBSDockingBase(), BuildStatusMessage()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, InvalidOperationException(), OpenConnection(), DatabaseFixture(), Perpetuum.Tests.Integration.Infrastructure, if()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAveragePrice(), Factory(), LoadPrices(), GetAverageWorldPriceByComponents(), GetDefaultPrice(), Perpetuum.Items

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveEnablerExtension(), RemoveResearchCost(), if(), foreach(), HasDuplicatePointTypes()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), if(), Perpetuum.RequestHandlers, HandleRequest(), BaseListFacilities()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, GetBossInfoByFlockID(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder(), if()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), OnAction(), ModifyValueByReactorRadiation(), AcceptVisitor(), AddProperty(), Perpetuum.Modules

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountBan(), if()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), UnlockSpark(), if(), SetSparkState(), SparkHelper()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, FromDelta(), IsBetween(), return(), GetHashCode(), Perpetuum, ToString()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, HandleRequest(), FittingPresetDelete, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, if(), HandleRequest(), SocialDeleteFriend, using(), Perpetuum.RequestHandlers.Socials

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, foreach(), CompositeArtifactGenerator(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnError(), Perpetuum.Modules, OnAction(), AcceptVisitor(), ModifyValueByReactorRadiation(), AddProperty()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Perpetuum.Items, Activate(), if(), RespecToken, PerpetuumException()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, IIPAddressesProvider, GatewayAddresses(), DnsAddresses(), UnicastAddresses(), Open.Nat.Utils

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, OnPropertyChanged(), Perpetuum.AdminTool.Translations, HasValue(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, HandleRequest(), foreach()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, HandleRequest(), foreach(), MarketFlush(), using(), Perpetuum.RequestHandlers.Markets

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), DefaultZoneUnitRepository(), Delete(), Insert()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), CorporationSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, HandleRequest(), using(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, if()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), PerpetuumException(), IntrusionSAPGetItemInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, ForceRemove(), Update(), GangInviteInfo(), if()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, ToPlayerOrGetOwnerPlayer(), GetCharacters(), Perpetuum.Zones, SendMessageToPlayers(), GetPlayer(), GetPlayerOrThrow()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Perpetuum.AdminTool.Settings, AppSettingsStore, Load(), if(), Save()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, Perpetuum.Data, if(), FindUnsupportedKeywords(), catch(), foreach()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceManager, GetPresences(), CreatePresence(), AddPresence()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, IAccountRepository, GetBySteamId(), Get(), GetAccessLevel(), Perpetuum.Accounting

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, if(), Perpetuum.AdminTool.Export, SaveAs(), ExportScriptViewModel(), CopyToClipboard()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, if(), using(), Perpetuum.RequestHandlers.Missions, MissionDeliver(), HandleRequest()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), Identifier(), OfNullableLong(), OfNullableInt(), Perpetuum.AdminTool.Editing

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), if(), ZoneSetRuntimeZoneEntityName, Perpetuum.RequestHandlers.Zone

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, GetProperties(), Perpetuum.Modules.EffectModules, CreateEffect(), ShieldHardenerModule(), UpdateAllProperties()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, AddNewEntityName(), Add(), Perpetuum.AdminTool.Editing, Clear(), ChangeQueue

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), NeuralyzerModule(), foreach(), if(), Perpetuum.Modules

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, if(), OnGathererMaterial(), Perpetuum.Modules, CalculateEp(), GathererModule()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), SeasonDetailView(), InitializeComponent(), Perpetuum.AdminTool.Views, OnBackClick()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), if(), foreach(), Exception(), Discover(), catch()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, SetCorePerTick(), OnTick(), if(), CoTEffect, Perpetuum.Zones.Effects

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, OnDamageTaken(), foreach(), IncrementPlayerScore(), IncrementNpcScore(), OnTakeOver()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneDecorSet, HandleRequest()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Visit(), ItemRepairer, foreach(), Repair(), Perpetuum.Items

### Community 850 - "Entity (Community 850)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), foreach(), OnUpdateProperty(), Module(), if(), ApplyRobotPropertyModifiers()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks(), for(), DirectPresence(), CreateFlockConfigurationBuilder()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, foreach(), catch(), OnPropertyChanged(), RebuildPickItems(), if(), RefreshFilter()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, HandleRequest(), ZoneCleanBlockingByDefinition(), foreach(), Perpetuum.RequestHandlers.Zone, if()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), Perpetuum.RequestHandlers, if(), PerpetuumException(), HandleRequest()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles, using(), HandleRequest()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, if(), CategoryFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, OnFilterChanged(), MatchesFilter()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), OnCancelClick(), Perpetuum.AdminTool.Views, InitializeComponent(), NewTemplateWindow()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, IsVisible(), GetAveragePriceByMarket(), GetBaseEid(), CreateCollector(), InsertAveragePrice()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, AddInfoToDictionary(), NodeUnlocked(), GetUnlockedNodes(), CachedTechTreeService(), Perpetuum.Services.TechTree

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, DistanceConstants, GetEnumDictionary(), foreach(), if(), Perpetuum.Zones

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), CreateLongIDGenerator(), IntIDGenerator(), CreateIntIDGenerator(), Perpetuum.IDGenerators

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), ItemShop(), PerpetuumException(), UpdateGlobalPurchaseCount(), if(), GetAll()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnTargetDefinitionIdChanged(), OnSelectedPackageChanged(), InitializeMaterialLists()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), if(), AccountOpenCreate(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, HandleRequest(), if()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), ScoringModeOption(), OnPropertyChanged(), ValidateStep1(), foreach(), if()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, foreach(), catch(), MarketGetInfo, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty(), Perpetuum.Modules, SetupEffect()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Converter, GetAllByCharacter(), DeleteFromDb(), Convert(), InsertToDb(), Perpetuum.Groups.Corporations.Applications

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), NpcSetSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), Perpetuum.PathFinders, HeuristicCalculator(), _calculator(), Calculate()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, AccountGet(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), InitializeComponent(), if(), PackagesView()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetThresholds()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, FillModuleActivators(), Enter(), Update(), ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), while(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), CompareTo()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, GetWorldTargets(), TeleportWorldTargetHelper(), foreach(), Perpetuum.Zones.Teleporting, if()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), AwardPseudoThreats(), if(), Remove(), AddOrRefreshExisting()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), GetArtifacts(), IArtifactReader

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), catch(), LoadAsync(), OnPropertyChanged(), ShowPackagesPanel(), NewSeason()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), InitializeComponent(), AddNpcLootRowWindow()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), if(), foreach(), ChannelManager(), LeaveChannel(), UpdateChannel()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, HandleRequest(), ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnNameChanged(), OnItemCountChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnPropertyChanged()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, Perpetuum.RequestHandlers.Production, if(), ProductionRemoveFacility(), HandleRequest(), using()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, fixed(), if(), while(), Perpetuum.Threading, Update()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Perpetuum.Threading, if(), Dispose(), Create(), AnonymousDisposable()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), Enter(), ToGuardCombatDroneAI(), ToAttackCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, GetNpcLootInfos(), ILootService, GetFlockLootInfos(), GetIntrusionLootInfos()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, IProcess, Perpetuum.Threading.Process, Start(), Update(), Stop()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddKeyWindow(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateSapAttackersSpawn(), SapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), AddSafeSpawnPoint(), HandleRequest(), NpcPlaceSafeSpawnPoint

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, InitializeComponent(), AddTemplateRelationRowWindow(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), return(), InsuraceFacility(), InsuranceBuy(), GetInsurancePrice(), foreach()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, if(), MissionStart()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, if(), for(), action(), using(), Perpetuum

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), HandleRequest(), switch(), Perpetuum.RequestHandlers, GetMyKillReports

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Contains(), Clear(), Remove(), IIndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), IsArmed(), Perpetuum.Zones.Effects, Detonate(), Arm()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), Refresh(), foreach(), Perpetuum.AdminTool.ViewModels, LoadAsync()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), CombatPrimaryLockSelectionStrategySelector(), Create(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, GetCurrentDayTime(), if(), OnSubscribe(), Perpetuum.Services.Daytime, Subscribe(), Update()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, ToCharacter(), Perpetuum.Accounting.Characters, if(), GetCharacterIDs(), foreach()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, if(), Equals(), TerrainLock(), AcceptVisitor()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList(), RobotTemplateRequestHandler()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), for(), switch(), ReadMissionInProgressByRecord(), if(), FindMyStructure()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), CompositeLootGenerator(), foreach(), GetInfos()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), AccountDelete(), HandleRequest()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools, AccountUnban(), HandleRequest()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_price_recalculation_procedure_exists(), InsuranceQueryTests, Perpetuum.Tests.Integration.Data, The_insurance_prices_columns_have_the_types_the_code_reads_them_as()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, ToDictionary(), GoodiePack, if(), for()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, ExecuteTerraforming(), if(), FillBufferWithCurrentAltitude(), return(), DisplaySlopesFromBuffer(), CalculateBufferOffset()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, catch(), if(), Perpetuum.Modules, DoHarvesting(), LargeHarvesterModule(), CreateBeam()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, FromRecord(), InsertToDb(), MissionResolveInfo, if(), Perpetuum.Services.MissionEngine.Missions

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, ArtifactLootItems(), TrainingArtifactLootGenerator(), if(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Initialize(), Activate(), ServerWideEpBooster, Perpetuum.Items, AddProperty()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetSave(), Perpetuum.RequestHandlers.FittingPreset, using()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, using(), ForceDockAdmin(), ForceDock, HandleRequest(), Perpetuum.RequestHandlers

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionLineStart(), HandleRequest(), if()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, PresenceFlocksViewModel(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, catch(), foreach()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), Perpetuum.AdminTool.Common, EnumIntConverter, Convert(), ConvertBack()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, Perpetuum.Services.HighScores, GetCharacterHighScores(), GetHighScores(), HighScoreService, where(), UpdateHighScore()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange(), CheckCombatState(), CheckActiveModules(), CheckContainerType()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, RandomResearchKit(), IsMatchingWithItem(), if(), Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), CharacterWizardData(), Perpetuum.RequestHandlers.Characters, CreateCharacterWizardData(), HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Build(), WithStrategy()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, ChannelCreateForTerminals(), HandleRequest(), foreach(), if()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), foreach(), CorporationDocumentOpen, if()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), SetHomeRange(), FromDictionary(), Factory(), action(), Perpetuum.Zones.NpcSystem.Flocks

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), if(), GetKioskInfo(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), if(), MissionReset(), using()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, return(), SetFlag(), HasFlag(), EntityAttributeFlags(), Perpetuum.ExportedTypes

### Community 980 - "Entity (Community 980)"
Cohesion: 0.29
Nodes (7): IState.cs, _onEnter(), _onExit(), Perpetuum.StateMachines, IState, _onUpdate(), Create()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, TryCreate(), Perpetuum, if(), RegisterCreator()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Log(), if(), BuildCommand(), PerpetuumException(), Perpetuum.Common.Loggers

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), DeleteAllRegistered(), if(), CorporationDocumentConfig(), ToDictionary(), CorporationDocument()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, ZoneStorage, GetNameByZoneId(), Perpetuum.Zones, return(), Get()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, using(), Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach(), MissionFlush()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), if()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), CharacterRename(), HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), SocialBlockFriend, if(), HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, TechTreeResearch, Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest(), using()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, using(), ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet(), using(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, EnqueueMiningLog(), MiningLogEntry, while(), Update(), Factory(), Perpetuum.Zones

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceZone(), SetTargetTeleport(), SetSourceTeleport(), SetTargetZone(), TeleportDescriptionBuilder(), SetType()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, foreach(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnPresenceExpired(), if()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), CreateMemberInZone(), Log(), if(), RespawnAllDeadNpcs(), NormalFlock()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, OnAction(), if(), CoreBoosterModule(), ConsumeAmmo()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), DivideTicks(), Max(), Divide(), Min(), Perpetuum

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, TerrainDegradeOperation(), Prepare(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI, ProcessNpcThreats(), Visit(), if()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, if(), HandleRequest(), ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, WriteToSql(), Perpetuum.Services.ProductionEngine, Init(), Factory(), for(), ToDictionary()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), DoBeams(), CheckReinforcements(), ExpireWave(), DoSpawning(), OnSpawning()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, NewEntityWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), OnCreateClick()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports, GetCommon(), GetAllByCharacter(), ISparkTeleportRepository

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterDelete(), using()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, using(), if(), HandleRequest(), IntrusionSetDefenseThreshold

### Community 924 - "Entity (Community 924)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, ExecuteHelper(), foreach(), Execute(), if(), DbQuery(), SetParameter()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigDict(), GetDefinitionConfigUnits(), return(), HandleRequest(), Perpetuum.RequestHandlers

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), catch(), CharacterCheckNick()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), while(), foreach(), CreateTerrainDataFilename(), for(), if()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, return(), ToGenxyString(), Position(), EntityDefaultOptions(), Perpetuum.EntityFramework

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, if(), AcceptVisitor(), IntrusionScannerAmmo(), ModifyCycleTime(), Perpetuum.Zones.Scanning.Ammos

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using(), ProductionLineSetRounds()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, LevelTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), if(), AcceptVisitor()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRefinery, OutpostPrototyper, OutpostMill, OutpostResearchLab, Perpetuum.Services.ProductionEngine, OutpostRepair

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, Perpetuum.Services.TechTree, NodeUnlocked(), ITechTreeService, GetUnlockedNodes(), AddInfoToDictionary()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, if(), AddWithStack(), foreach(), AddMany()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), HostStateService, catch(), Perpetuum.Host, OnStateChanged()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileTeleport(), VisitMobileStrongholdTeleport(), VisitTeleport()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), Perpetuum.Zones.Effects, OnRemoved(), OnTick(), InvulnerableEffect

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Rollback(), InDoubt(), _onCommit(), Perpetuum.Data, Prepare(), Commit()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, WarmUpEnergyState(), PBSArmorRepairerNode(), ActiveEnergyState(), EnergyStateFactory(), if(), foreach()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, ClearTrade(), AddTrade(), GetTrade(), ITradeService

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), SpreadAggro(), if(), NpcReinforcementSpawner(), foreach(), CleanupAllAttackers()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), IThreatManager, Clear()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopList, HandleRequest(), PerpetuumException(), if()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, AnonymousObserver(), _onNext(), _onError(), Perpetuum.Reactive, _onCompleted()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), CharacterGetProfiles(), foreach(), if(), Perpetuum.RequestHandlers.Characters

### Community 985 - "Entity (Community 985)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, NotImplementedException(), InsertMember(), PerpetuumException(), GangRepository(), foreach(), if()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportDelete(), using()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), FirearmWeaponModule(), Perpetuum.Modules.Weapons, AddProperty(), CheckAccuracy()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnError(), Perpetuum.Modules.EffectModules, CanApplyEffect(), SetupEffect(), OnApplyingEffect(), AcceptVisitor()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), IHighScoreService, GetCharacterHighScores(), Perpetuum.Services.HighScores, GetHighScores()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Update(), ToHunterRetreatAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterSelfDestructAI()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, EconomyInsuranceView(), InitializeComponent(), OnLoaded(), Perpetuum.AdminTool.Views, if()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Update(), Delete()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, foreach(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSelector(), SelectRandomFlockByPresence(), if()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, HandleRequest(), using(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, if()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, if(), Perpetuum.Modules.EffectModules, AcceptVisitor(), ArmorHardenerModule, SetupEffect()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), AddProperty(), AcceptVisitor(), CanApplyEffect()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, HandleRequest(), if(), using(), CorporationHangarPayRent, Perpetuum.RequestHandlers.Corporations

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, LoginWindow(), if(), InitializeComponent(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, OnConfirmClick(), InitializeComponent(), ConfirmSqlWindow()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, AnalyseReceivedResponse(), Search(), ISearcher, Receive(), Open.Nat.Discovery

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, GetAltitude(), for(), CylinderIntersection(), Perpetuum.Zones, LineOfSight(), LOSResult

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, foreach(), PassiveHackingSAP(), UpdatePlayerScores(), CheckPlayersInRange(), if(), CheckInactivePlayers()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): LandMine.cs, UpdateVisibility(), IsDetected(), CheckDeploymentAndThrow(), OnDead(), if(), GetThis()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), PopRelic(), Perpetuum.Services.Relics.Relics, if(), ArenaRelic

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Check(), if(), Argument(), Perpetuum, PerpetuumException()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), if(), PerpetuumException(), GetFinishedAndLastMissions(), SelectAndStartRandomMission(), SelectAndStartConfigMission()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), foreach()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), TryGetRobotFromZone(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), switch()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), using()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, GetActivePresence(), if(), ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, HasActivePresence(), GetAllActivePresences()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, UpdatePlayerVisibility(), ProximityProbe, Perpetuum.Zones.ProximityProbes, AcceptVisitor(), OnUnitsFound(), GetNoticedUnits()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, PBSRenameNode, HandleRequest(), using()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, if(), SetAlive(), SetLoots(), using(), incrementLifeSpan(), PopRelic()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), FeedWithItems(), CoreFromEnergyWell(), ToDictionary()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, await(), OnFirstLoaded(), EconomyNicFlowView(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow(), OnReloadClick(), OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), Perpetuum.RequestHandlers, if(), HandleRequest(), using()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToAggressorAI(), UpdateHostile(), Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), lock(), catch(), EventListenerService(), if(), NotifyListeners()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), TryParseAdminCommand(), CommandDelegate(), commandMethod(), IsAdminCommand(), Perpetuum.Services.Channels.ChatCommands

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef, foreach(), catch(), HandleRequest()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Clear(), Contains(), CopyTo(), ContainsKey(), TryGetValue(), Perpetuum.Collections

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, HandleRequest(), ProximityProbeRemove, if(), Perpetuum.RequestHandlers.Zone, using()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnCancelClick(), InitializeComponent(), OnOkClick(), Perpetuum.AdminTool.Views, AttributeFlagsPickerWindow()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithPosition(), WithSourcePosition(), BeamBuilder(), WithDuration(), if(), WithTargetPosition()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, if(), BuildCommand()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), CorporationInviteReply(), using(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), AddProperty(), ArmorRepairerBaseModule(), Perpetuum.Modules, ArmorRepairModule(), AcceptVisitor()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, Perpetuum.RequestHandlers.Zone, FieldTerminalInfo, HandleRequest(), if(), PerpetuumException()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), if(), foreach(), ItemPacker, Perpetuum.Items, Pack()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings(), foreach(), using()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): Logger.cs, Error(), Exception(), Logger(), Perpetuum.Log, DebugInfo(), DebugWarning()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, foreach(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, PlaceOneType(), GenerateRandomPointsOnly()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), CharacterFittingPresetRepository(), Perpetuum.Robots.Fitting, GetAll(), Get()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), while(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, if(), OnRiftRemovedFromZone()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, ListEnvironmentDescriptions(), IEnvironmentHandler, CollectEnvironmentFromPosition(), SampleEnvironment(), Perpetuum.Zones.Environments

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), Build(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, ZoneForceDeconstruct, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateDelete()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), if(), GangInvite(), HandleRequest()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, if(), Perpetuum.RequestHandlers, PerpetuumException(), SignInSteam(), LoadAccount()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, RemoveInvitesByGang(), Perpetuum.Groups.Gangs, if(), GetInvite(), foreach()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), Perpetuum.AdminTool.Views, if(), OnFirstLoaded(), InitializeComponent()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsBlocked(), IsPassable(), if(), DamageToPlantOnArea(), ClearPlantBlocking(), for()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, if(), CreateUnit(), GetAllPublicDockingBases(), DockingBaseHelper(), return(), UnitHelper()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), INpcPresence, IsActivePresence(), Perpetuum.Zones.NpcSystem, SetActivePresence()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), KioskInfo

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, OnGangDisbanded(), RemoveInvite(), GetInvites(), Stop(), Perpetuum.Groups.Gangs, foreach()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, ProfitingOwnerSelector, Perpetuum.Services.MarketEngine, if(), Visit(), GetProfitingOwner()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), Advance_SimpleTarget(), WriteSuccessLog(), PerpetuumException(), MissionTargetInProgress(), AdvanceTarget_WithQuantity()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, if(), AccountConfirmEmail()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree, TechTreeInfoService

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, if(), foreach(), DefaultZoneUnitReader(), GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, if(), Perpetuum.RequestHandlers.Zone, for(), HandleRequest()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, Perpetuum.Zones.PBS, GetMaxRegisteredCount(), GetRegisteredCharacters(), CharactersRegisterHelper(), ReloadRegistration()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter, using()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests, The_database_accepts_a_connection(), Writes_are_disabled_unless_explicitly_allowed(), The_connection_string_comes_from_perpetuum_ini()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), RemoveInvite(), Perpetuum.Groups.Gangs, GetInvites(), IGangInviteService

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), PollAnswer

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, ExtensionBuyEpBoost(), if(), using(), HandleRequest()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, LoadSettingsFromFile(), if(), SettingsLoader(), foreach()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Parse(), Message(), Perpetuum, ToBytes(), ToString()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, if(), using(), CleanEnvironmentWithMirrorAndTurns(), DrawEnvironmentWithMirrorAndTurns(), foreach(), CleanEnvironmentFromLayers()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, while(), RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), CategoryFlagsMask()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, AddEffect(), RemoveEffect(), IZoneEffectHandler, Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), ToDictionary(), if(), Perpetuum.Zones.Teleporting, AcceptVisitor()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, if(), ZoneGetZoneObjectDebugInfo()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterRetreatAI(), Update(), ToHunterPatrolAI()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), InactiveAI()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): Behavior.cs, switch(), AggressiveBehavior(), Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, using(), Perpetuum.RequestHandlers, RobotEmpty, HandleRequest()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), Perpetuum.Tests.Infrastructure, if(), lock()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, EPBonusEventService(), Dispose(), Init(), using(), if()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDeleteMyApplication, if()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Perpetuum.Zones.Beams, IBeamService, Clear()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, if(), MissionArtifactGenerator()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), SendToOne(), if(), Channel(), GetMember()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), HandleMessage(), TryGetGameTimeMessage()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Perpetuum.Zones.Teleporting, ToDictionary(), GetTeleportDescriptions(), Activate(), AcceptVisitor()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition, foreach()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, NotImplementedException(), PerpetuumException(), SparkTeleportRepository(), if(), CreateFromRecord()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), GetStaticZoneEffects(), catch()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree, GetNodes()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, GetRandomPos(), CheckResult(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, UnitPropertiesUpdatePacketBuilder(), foreach(), Build()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), AppendTopScoresToPacket(), if(), OnDead(), GetWinnerCorporationEid()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionLineDelete()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleEnvironment, using()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy, HandleRequest(), using()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, MineralScanResultUploadFromItem, using(), HandleRequest()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, CompositeArtifactReader(), AddReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), IBlobHandler, ApplyBlobPenalty(), Perpetuum.Zones.Blobs

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, CheckDockedState(), Create(), IContainerAccessChecker, Perpetuum.Containers, switch()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionUpgradeFacility, HandleRequest()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), Perpetuum.Log.Loggers, Log(), DelegateLogger()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), using(), PBSSetEffect, Perpetuum.RequestHandlers.Zone.PBS

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, HandleRequest(), GetNews, if()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), SlopeLayer(), CheckSlope(), for(), UpdateSlopeByArea()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), Unpack(), Perpetuum.Items, ItemUnpacker

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), if(), Visit(), Perpetuum.RequestHandlers.Zone

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), Perpetuum.Wallets, GetBalance(), OnCommited(), Wallet()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), Perpetuum.Units.DockingBases, UndockSpawnPositionSelector, SelectSpawnPosition()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionResolveTest(), if()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), Perpetuum.Collections, LazyLookup(), GetEnumerator()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), GoodiePackRedeem(), Perpetuum.RequestHandlers, using()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, if(), HandleRequest(), GetIntrusionMySitesLog, Perpetuum.RequestHandlers.Intrusion

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, if(), Create(), Modify(), switch(), ItemPropertyModifier()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, toDictionary(), TrackedMail, if()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): StackTo.cs, Perpetuum.RequestHandlers, StackTo, foreach(), catch(), HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), for(), Perpetuum.Zones.Terrains, IsValidPosition()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetList

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), if(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, FindClosestWalkable(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, CheckResult(), Find()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, RedeemableItemList(), HandleRequest(), using()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID(), foreach()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), CreatePresence(), AddPresence(), if(), PresenceManager()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), HandleRequest(), using(), Perpetuum.RequestHandlers.Channels

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelLeave(), if()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentDeliver

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterNickHistory

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, Perpetuum.Services.Seasons, RecordActivity(), OnCharacterLogin()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Account, ToDictionary(), ForceConfirmEmail(), Perpetuum.Accounting

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Perpetuum.Services, DoRefresh(), ArtifactRefresher, Update()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), CharacterList(), foreach(), Perpetuum.RequestHandlers.Characters

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), NullMovement, Perpetuum.Zones.Movements, Update()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials, GetMaterialInfo()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationProgramCapsule(), Activate(), CalibrationCapsuleRecord(), Perpetuum.Items

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, foreach(), catch(), ProcessManager(), StopProcess(), if()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, catch(), LogExceptions(), if(), Perpetuum

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), OnPropertyChanged(), catch(), foreach(), if()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, Perpetuum.RequestHandlers.Markets, MarketInsertStats, HandleRequest(), using()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnConnectionCreated(), Init(), OnSave()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), GetStanding(), GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultCorporations()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), ExtensionReader(), GetEnablerExtensions(), if(), GetCharacterDefaultExtensions()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration(), ToString()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, JumpAnywhere(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), using(), HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), CorporationHangarListAll(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, using()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Perpetuum.AdminTool.Common, InverseBoolConverter, Convert(), ConvertBack()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, Perpetuum.AdminTool.Npc, LoadAllAsync(), LoadByPresenceAsync(), FlockSummary

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, OnRequipUnit(), lock(), DamageProcessor(), if(), ProcessDamage()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, GetLootItemBuilder(), RelicLootItems(), RelicLootGenerator(), RelicLoot(), if()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, NullLootGenerator, GetInfos(), Generate(), Perpetuum.Services.Looting

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, DefinitionConfig(), if(), ToDictionary(), Perpetuum.EntityFramework

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Create(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, Perpetuum.RequestHandlers, HandleRequest(), StackSelection, using()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), if(), Perpetuum.Zones.NpcSystem.AI, SentryTurretIdleAI()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetValue(), Perpetuum.Zones.Terrains, GetAltitude(), IAltitudeLayer

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), Perpetuum.RequestHandlers.Production, ProductionReprocess(), HandleRequest()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Artifact(), Perpetuum.Zones.Artifacts, ToString(), ToDictionary()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), ArtifactLoot(), Perpetuum.Zones.Artifacts, IArtifactLoot

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, HandleRequest(), SendRobotTemplateList(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, OnMineralScanned(), Visit(), Perpetuum.Zones.Scanning.Scanners, if()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), PBSSetBaseDeconstruct, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): Observer.cs, Perpetuum.Reactive, OnError(), Observer, Subscribe(), Dispose()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, HandleRequest(), using(), MailDelete, Perpetuum.RequestHandlers.Mails

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefine(), using()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), catch(), using()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, StandingList(), Perpetuum.RequestHandlers.Standings, HandleRequest(), if()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), Perpetuum.Robots, foreach(), if()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, Init(), GetAll(), CachedRobotTemplateReader()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, if()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockDelete(), HandleRequest()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), UpdateVisibility(), GetVisibleUnits(), if(), GetThis()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), CorporationSetColor, using(), Perpetuum.RequestHandlers.Corporations

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteDelete

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteStart

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Ping, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), ToAggressorAI(), Exit(), Perpetuum.Zones.NpcSystem.AI, ReturnToHomePosition()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, HandleRequest(), PollGet, Perpetuum.RequestHandlers, if()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, switch(), HandleCorporationCommand(), Factory(), GetOrAddCorporation(), Perpetuum.Groups.Corporations

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, using(), ProductionGetCPRGFromLine(), HandleRequest()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRetrieve

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Dock, Perpetuum.RequestHandlers.Zone, using()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, HandleRequest(), CharacterTransferCredit, Perpetuum.RequestHandlers.Characters, if()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts(), TrainingZoneArtifactReader

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact(), IArtifactRepository

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), if(), Destination(), CustomRiftConfig(), CustomRiftConfigReader()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Clear(), Log(), Perpetuum.Tests.Fakes, lock()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), IsDefinitionDynamic()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, Open(), LootInfo(), Gift()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, SendStateToClient()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), if(), WallHealerDeployer(), return(), InitMedicine()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules, DetectionModule()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, CalculateValue(), IsRelated()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), Perpetuum.Builders, Build(), AnonymousBuilder()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), foreach(), CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), ProductionSpawnCPRG, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Threat(), Multiply()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, using(), ZoneDecorLock, HandleRequest()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), HandleRequest(), PickRandom()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, RequestHandlerProfiler(), IRequestHandler, HandleRequest(), Perpetuum.Host.Requests

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, if(), ToDictionary(), UnlockedSpark(), Perpetuum.Services.Sparks

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SignOut

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, GetRifts

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMulti(), using(), HandleRequest()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, CorporationDocumentTransfer, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSetParameter

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationDeleteApplication, HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetPlayerKiller(), GetMessage()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, if(), catch(), using(), Init(), RecalculatePricesAndRenewOrders()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), MarketAveragePriceEntry(), Perpetuum.Services.MarketEngine, if()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RedeemableItemActivate()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), TurretAI(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, ToEnumerable(), while(), return()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), Perpetuum.RequestHandlers, GetZoneConfigDictionary(), HandleRequest()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, GiftOpen(), HandleRequest(), using()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), if(), Perpetuum.Zones.Beams, GetBeamDelay()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, if(), CharacterSetAvatar, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, ServerInfoService(), Update(), if(), Perpetuum.Services.Relay

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, FindNextRoamingPosition(), IsAllNotIdle(), RunTask(), Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, FindSpawnPosition(), RiftManager(), SpawnRift(), PveRiftSpawnPositionFinder(), PvpRiftSpawnPositionFinder()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAllSetsAsync(), LoadMembersAsync(), LoadAggregateFieldsAsync(), LoadThresholdsAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyAreaToByteArray(), Perpetuum.Zones.Terrains, IUpdateableLayer, CopyFromStreamToArea()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Factory(), Scanner(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, Perpetuum.Zones.Terrains, GetMaterialLayer(), GetLayerByType()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), CorporationHangarFolderSectionDelete(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogClear

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), RegisteredPlayer(), foreach(), OnPeriodOver(), if()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Create(), CommandArgs(), Perpetuum.Services.Channels.ChatCommands, AdminCommandData

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerUpdated(), LayerAreaUpdated(), Perpetuum.Zones.Terrains, INotifyLayerUpdated

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, if(), foreach(), SaveToDb(), PBSEnergyWell(), return()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), if(), CharacterTransactionLogger, Perpetuum.Accounting.Characters

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), CanRefresh(), ApplyFilter(), OnOrderTypeFilterChanged(), if()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, if(), MissionGetOptions(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), HandleRequest(), ProductionCancel(), Perpetuum.RequestHandlers.Production

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, using(), Perpetuum.RequestHandlers, MineralScanResultCreateItem, HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), Perpetuum.Modules, TryGetMiningAmmoModifier(), CalculateValue(), ApplyMiningAmountModifier()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationRename(), HandleRequest()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationMyStandings(), HandleRequest()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetDelegates

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), HandleRequest(), CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos(), ITechTreeInfoService

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), AccountCreate(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, Perpetuum.RequestHandlers, HandleRequest(), LoadAggregateInfos(), GetAggregateFields()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, Builder(), TransactionLogEvent

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminListAll(), foreach()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest(), PBSNodeInfo

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, LoadFromGenxy(), PopulatePicks(), RebuildSlots(), foreach(), if()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Build(), EffectPacketBuilder(), if(), Perpetuum.Zones.Effects

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Node(), CompareTo(), GetHashCode(), Perpetuum.Zones.NpcSystem.AI

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), if(), ItemPriceHelper(), foreach(), Visit()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), HandleRequest(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), return(), Update(), foreach(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetCenter(), GetRandomPosition(), Point(), Perpetuum, Ground()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), LoadExtensionCategories()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), AddProperty(), RemoteControlledUnit, Perpetuum.Zones.RemoteControl

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationTransfer

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), if(), GetWebResponse(), InvokeAsync(), SoapClient()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), Perpetuum.RequestHandlers.Zone.MissionRequests, RemoveMissionStructure, HandleRequest()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), Perpetuum.AdminTool.Loot, LoadAllAsync(), NpcLootRepository()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailSend, using()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetProduction(), Visit_MissionTargetRunsOnZone()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, Perpetuum.Network, SetKeepAlive(), catch(), fixed()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, AddInvite(), GangInviteService(), Start(), if(), Update()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), if(), GenxyException(), CanUse(), switch()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), PBSConnection(), if(), GetHashCode(), AddWeight()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): Guard.cs, ArgumentNullException(), IsNotNull(), Open.Nat.Utils, IsTrue(), IsInRange()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, if(), Perpetuum.Zones.Training, UseItem(), TrainingKillSwitch

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.33
Nodes (6): Zone.cs, UpdateUnits(), UpdateSessions(), MeasureUpdate(), if(), foreach()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), ChangeModule(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, IntrusionEnabler(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Intrusion

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), Perpetuum.Zones.PBS, if(), PBSObjectSaver()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, OnSummonSuccess(), Initialize(), Perpetuum.Zones.NpcSystem

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), return(), Perpetuum.Containers, GetOrThrow(), Container

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), CorporationPayOut, Perpetuum.RequestHandlers.Corporations, using()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, GangCreate(), using(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), using(), MailDeleteFolder, Perpetuum.RequestHandlers.Mails

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, EpForActivityDailyLog, foreach(), HandleRequest()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), Perpetuum.RequestHandlers.Missions, using(), HandleRequest()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ColoredConsoleLogger(), switch()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), foreach(), CompositeLogger(), Perpetuum.Log.Loggers

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, if(), for(), ProcessCircleHardEdge(), using(), UpdateControlInfoWithinRange()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ItemResearchLevelFilter(), ProductionComponent(), Perpetuum.Services.ProductionEngine, ProductionDecalibration(), Init()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), Perpetuum.Services.Sessions, if(), GetHashCode(), int()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadAsync(), IN(), for(), LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace, HandleRequest(), using()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Info_is_recorded(), RecordingLoggerTests(), Perpetuum.Tests.Unit, Exception_is_recorded_as_an_exception_event()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), HandleRequest(), if()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint, HandleRequest(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Update(), foreach(), Perpetuum.Groups.Corporations

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), ItemCountOnZone(), if()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), ZoneSOS()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, ToString(), VolunteerCEO, ToDictionary()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), if(), Build(), Perpetuum.Zones.Training.Reward

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), Perpetuum.AdminTool, OnStartup(), if()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Get(), ICharacterExtensions, Remove(), Perpetuum.Services.ExtensionService

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper(), foreach(), GetStrongholdTargets()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), AcceptVisitor(), CanApplyEffect(), Perpetuum.Modules.EffectModules, OnStateChanged()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, EnergyStateFactory(), PBSFacilityUpgradeNode(), if(), WarmUpenergyState(), ActiveEnergyState()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged(), OnAmountChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, HandleRequest(), using(), TransportAssignmentCancel, Perpetuum.RequestHandlers.TransportAssignments

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), AddSetMemberViewModel(), MatchesFilter()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, ExportScriptWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCloseClick()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, CorporationCreate(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), CorporationCeoTakeOverStatus(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, CheckEnablerEffect(), foreach(), if(), DrillerModule(), DoExtractMinerals()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items, IPropertyModifierCollection

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), Perpetuum.Modules, AddProperty(), AcceptVisitor(), OnAction()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, HandleRequest(), ProductionInsuranceDelete(), if(), Perpetuum.RequestHandlers.Production

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), Perpetuum, return(), ToString(), GetHashCode()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, ZoneCopyGroundType(), for(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), HandleOffensivePVPCheck(), ScanItems(), Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), DeliverMissionByRequest(), PerpetuumException()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, ArtifactScannerAmmo(), AcceptVisitor(), if()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), new(), using(), while(), if()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnAreaUpdated(), Layer(), for(), OnUpdated()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), GlobalTimer(), Perpetuum.Timers, IsPassed()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), ToDictionary(), StabilityBonusThreshold(), Perpetuum.Zones.Intrusion

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), Perpetuum.Services.Social, GetCharacterSocial(), SocialService

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, ITaggable, GetTagger(), Perpetuum.Units, Tag()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), ToString(), FriendInfo(), Perpetuum.Services.Social

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), GenerateTerritoryDictionary(), PBSGetTerritories, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, Perpetuum.AdminTool.ViewModels, AutoMarketStatisticsViewModel(), RefreshAsync(), Translate(), CanRefresh()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, if(), Perpetuum.RequestHandlers.Production, ProductionInProgressHandler(), HandleRequest()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Enter()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, HandleRequest(), using(), ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, return(), catch(), if(), DecorHandler(), SetDecor()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), while(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteSetTopic

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Create(), Build(), Validate(), ToDictionary()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), ZoneDrawBeam, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionFreeLockedEp()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter(), Update(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), return(), CheckAllowedTypesForAddAndThrowIfFailed(), foreach(), HasAccess()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetName, HandleRequest()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSearch

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, Query(), Perpetuum.Collections.Spatial, foreach(), while(), for()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, SendReimburseInfo(), Perpetuum.RequestHandlers

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, GetCredit(), SetCredit()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), PBSActiveObject(), LazyInitCycleTime(), Perpetuum.Zones.PBS, OnUpdate()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), RobotTemplatesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer, switch()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using(), ExtensionFreeAllLockedEpByCommand()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), EntityFactory(), Create()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Perpetuum, HandleRemovedCacheItem(), DateTimeOffset(), foreach(), Clear()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, GetNames(), return(), ToEnumerable(), for(), if()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, Perpetuum.Zones, GetPlayer(), IZoneManager, ZoneManager, TryGetPlayer()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest(), ForceStanding()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, ApplyFieldEffect(), GetTargetsByPosition(), AddProperty(), if(), FieldReactorStabilizerEffectGenerator()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, Perpetuum.RequestHandlers.Production, if(), ProductionHistory, HandleRequest()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, RealMaxSlotsPerCharacter(), CollectReprocessSession(), if(), ReprocessQuery(), Reprocessor()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, MassMailDelete, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, OnValidate(), CreateFromDictionary(), OnBuild()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, Perpetuum.RequestHandlers.Production, ProductionRepair(), using(), HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, PlantRule(), ToString(), CheckConsistency(), GetBlockingHeight(), return()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ItemInfo(), MaterialInfo, ToItem()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), Update(), FiniteStateMachine, Perpetuum.StateMachines

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), GateDeployer(), Perpetuum.Zones.Gates, Deploy()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCleanUp(), foreach()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), ValidateMessage(), TryGetValidPosition(), return()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnFlockRemoved(), OnPresenceExpired(), InterzoneRoamingPresence(), InterzonePresence(), if()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionPrototypeStart()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketTaxChange

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, Perpetuum.RequestHandlers, BaseGetInfo(), if(), HandleRequest()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), MarketStateRequestHandler(), GetMarketState(), Perpetuum.RequestHandlers.Markets

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, CharacterSettingsGet, Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, if(), HandleRequest(), TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), if(), Perpetuum.Containers, LimitedBoxContainer

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, ErrorPacketBuilder(), Perpetuum.Players, Packet(), Build()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetNote, if()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), MailUsedFolders, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), while(), Perpetuum.AdminTool.Economy, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), TryInvokeCommand(), AdminCommandRouter(), ParseAdminCommand(), if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, RefreshThreat(), PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), OnAction(), Perpetuum.Modules.Terraforming, using(), CreateBeam()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), Perpetuum.Deployers, if(), CanDeploy()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, if(), HandleRequest(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Update(), DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService, WasExtensionPointsCheckToday()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, CanDeploy(), PerpetuumException(), if(), CreateDeployableItem()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), GetTeleportDescriptions(), Perpetuum.Zones.Teleporting

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, Get(), IPresenceConfigurationReader, GetAll()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), if(), PerpetuumException(), LoadItemOrThrow(), Perpetuum.Items.Helpers

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, ProximityProbeSetName(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder, FindNextRoamingPosition()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), AddNews, using(), Perpetuum.RequestHandlers

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, if(), BuildConnectionString(), Perpetuum.AdminTool.Settings

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, while(), RobotTemplateRelationRepository(), LoadAllAsync(), Perpetuum.AdminTool.Templates

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, Build(), Generate(), while(), IsPassable()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, if(), TransferData(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleDecorEnvironment, using()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), GetHashCode(), Perpetuum.Items, ToDictionary(), ToString()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, if(), DirectionalScannerAmmo, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), if(), WriteLog(), ContainerLogger(), AddLogEntry()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, DeleteArtifact()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor, VisitLiquidLayer(), VisitGravelLayer()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails, MassMailOpen

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), catch(), PlayerMoveChecker(), Dispose(), PlayerMoveCheckQueue()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest(), GenerateConfigMissionOptions(), GenerateRandomMissionOptions(), GetFinishedAndLastMissions()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Perpetuum.Bootstrapper.Modules, if(), RelicsModule, Load()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), _converter(), Perpetuum.Converters, Convert()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, SetCredit(), GetCredit(), Perpetuum.Accounting.Characters

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), ApplyFieldEffect(), FieldEccmEffectGenerator(), AddProperty(), if()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, if()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest(), IntrusionSAPSubmitItem

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, ConvertBack(), Perpetuum.AdminTool.Common, Convert()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailOpen

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), MissionStartFromZone()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), GetExtensionHistory(), ExtensionHistory(), Perpetuum.RequestHandlers.Extensions

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), CorporationBulletinModerate(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, Grid, Size(), CalculateGridSize()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), Perpetuum.Services.Weather, WeatherMonitor(), WeatherEventListener()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Perpetuum.Threading.Process, Stop(), if(), catch(), Start()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionUnrepairItem

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone, ZoneKillNPlants

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSiteSetEffectBonus, HandleRequest()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ExtensionInfo(), ToString(), Perpetuum.Services.ExtensionService, ToDictionary()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, TrainingRewardRepository(), GetAllRewards(), TrainingReward()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, GetByDefinition(), Perpetuum.Items, DefaultPropertyModifierReader, Init()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, GetLootItems(), PrintDebug(), foreach(), if(), IsInAssignment()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), Perpetuum.Modules.ModuleProperties, switch(), CalculateValue(), ApplyEffectModifiers()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), CalculateValue(), MaxLockedTargetsProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, HandleRequest(), RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, using()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), Kill(), if(), IsHostile(), IndustrialTurret()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategy, ITeleportStrategyFactories, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), Perpetuum.Services.ItemShop, RemoveFromContainer(), CheckGlobalLimit(), CreateTargetItem()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), Update(), Enter()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), AddProperty(), Perpetuum.Modules, GangModule()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, HandleRequest(), using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), ValidateMissionObjectLocations(), if()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, HandleRequest(), RequestInfiniteBox, using(), Perpetuum.RequestHandlers

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, ToSimpleDictionary(), ToDetailedDictionary(), MassMail

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, SetID(), FlockConfigurationBuilder(), Build(), WithDefinition(), With()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, DiscordIntegrationHandler(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, if()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, _formater(), Format(), Perpetuum.Log.Formatters, DelegateLogEventFormatter()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, if(), IsNullOrEmpty(), foreach()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Update(), if(), Perpetuum.Robots.Fitting, Delete(), Insert()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, FindContainerOrThrow(), FindContainer(), ZoneExtensions, foreach()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), for(), GenxyWriter(), WriteChar(), if()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), Perpetuum.Services.Sparks, foreach(), Get()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), getWeatherState(), Perpetuum.Services.Weather, Update()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmo(), MiningAmmoModifier(), if(), MiningCycleTimeModifierProperty()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionListAgents()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetAveragePrices

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), for(), MineralExtractor(), MineralDistance()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, TotalOut(), foreach(), OnIsLoadingChanged(), OnPropertyChanged()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, GetDictionary(), catch(), Perpetuum, ICustomDictionary

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, AcceptVisitor(), LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), return(), Node(), if()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, if(), Update(), Stop(), Perpetuum.Host

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, return(), GetHashCode(), if()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, GetZoneEffects(), IZoneEffectRepository

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), GetAccountsWithCharacters(), Perpetuum.RequestHandlers.AdminTools

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, Perpetuum.Items, DefaultItemPropertyModifiers(), GetPropertyModifiers()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), if(), Perpetuum.Data

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), return(), if(), Set()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes, CreateDeployableItem()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer(), Terrain

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, SeasonModule, Load()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), DeletePortMappingRequestMessage()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), ContainsZone(), if(), GetZone()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), LoadAccount(), Perpetuum.RequestHandlers, SignInRequestHandler()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, HandleRequest(), ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, ZoneDebugLOS, HandleRequest()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, BuildCommand(), Perpetuum.Accounting

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Request, ZoneRequest(), Perpetuum.Host.Requests

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), ZonePBSTest, Perpetuum.RequestHandlers.Zone

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), if(), EconomyRepository(), using()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, if(), DrawEntriesOnBitmap(), foreach(), DrawAllTargetsOnZone()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure, Dispose()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.40
Nodes (5): Chat.cs, Perpetuum.RequestHandlers, HandleRequest(), catch(), if()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), SelfDestructCountdownEffect

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, ToDictionary(), Perpetuum.Services.Sparks

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketSetState()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), CorporationMember, Perpetuum.Groups.Corporations

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), GiveExtensionPointsToAccounts(), foreach(), InformAffectedCharacters()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, IntIDGenerator(), GetNextID(), Perpetuum.IDGenerators

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility(), if()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, ToInactiveAI(), Exit(), WriteLog(), AttackHostile()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, IEntityVisitor, Visit()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, HandleRequest(), ZoneNpcFlockNew(), Perpetuum.RequestHandlers.Zone

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, IMineralNodeGenerator, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, GetAll(), IZoneUnitReader, Perpetuum.Zones.ZoneEntityRepositories

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Update(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, IsPresenceInSpawningState()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor, HandleRequest()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory, HandleRequest()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, HandleRequest(), GetDistances, Perpetuum.RequestHandlers

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Format(), Perpetuum.Log

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), Create(), AnonymousEnlistmentNotification(), _onCompleted()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), Perpetuum.Log.Loggers, Log(), BufferedLogger()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, SparkTeleportList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), HandleRequest(), Perpetuum.RequestHandlers.Trades

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, Compute(), IEquipmentSetBonusCalculator

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications, HandleRequest()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), SendVolunteerStatusToMembers(), GetExpiredVolunteers(), if()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ProductionRefreshInfo, ToString(), Perpetuum.Services.ProductionEngine

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), if(), for(), Perpetuum.Zones.Terrains

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), AccountEpForActivityHistory(), Perpetuum.RequestHandlers

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, IUnitVisibility, GetLineOfSight()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, TransferToConnections(), AddToDictionary(), ICorePumpHandler

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), ProcessCreditPayments(), if(), AccountCreditHandler()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, ChannelList(), HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelRemoveBan()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, ChannelMyList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), PerpetuumException()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), LoadFromClone(), Perpetuum.AdminTool.NewRobot

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, IArtifactLootGenerator, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetTopic()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), Remove(), return(), Perpetuum

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, IPendingChange, ToSql(), Perpetuum.AdminTool.Editing

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, BuildPacket(), VisitLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, TriggerMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), OnAction(), Perpetuum.Modules

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Factory(), Collect(), Perpetuum.Services.ProductionEngine, if()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed(), HandleRequest()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, ConvertTo(), IConvertible, Perpetuum.Converters

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), Perpetuum.EntityFramework, IDynamicProperty

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), IsHostile(), Turret(), LockHostile()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach(), GetNonPersistentArtifactIds()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), if(), Perpetuum.Services.Relay

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneUpdateStructure

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGlobalMute

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, SocialGetMyList, HandleRequest()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, IProductionDataAccess, GetDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), return(), if(), foreach()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, EpForActivityLogEvent(), ToDictionary()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, HandleRequest(), CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, UpdatePoints(), GetAvailablePoints(), AddAvailablePointsToDictionary()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), ICombatLogSaver, Perpetuum.Zones.CombatLogs

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSpawnComponents()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, Perpetuum.Services.Trading, ToDictionary(), GetTradeInfo(), ItemTradeInfoBuilder

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Position(), ToArea(), Diagonal(), Contains()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), ReturnToHomePosition(), AttackCombatDroneAI(), if()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, Perpetuum, GetCallStack(), if()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), CalculateValue(), Perpetuum.Items.Ammos

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, HandleRequest(), TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEffects()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, ProductionComponentsList(), HandleRequest()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), ExtensionPrerequireList(), Perpetuum.RequestHandlers.Extensions

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), Perpetuum.RequestHandlers, GetCommands

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), UseItem

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, CombatLogHelper(), GetUnitInfo()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders(), HandleRequest()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), Perpetuum.Deployers, ItemDeployerHelper()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetState()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), Perpetuum, if()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, using(), Post()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry(), ToXml()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses, if()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetSpecificPortMappingEntryRequestMessage()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, HasFreeSlot(), DeselectCharacter(), Perpetuum.Services.Sessions

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, CalculateValue(), GeoScannerAmmo(), AddProperty()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, ToBytes(), IMessage

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, EffectsModule

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), ILoggerCache, Perpetuum

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, OnAfterPropertyChanging(), ArmorMaxProperty()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), if()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SpecimenProcessingSAP(), SendProgressToPlayer(), SiegeItem()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), TryAdd(), OnPropertyChanged(), if()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder(), Build(), Perpetuum.Units

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, if(), Perpetuum.Zones.NpcSystem, GetEpForNpc()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, for(), DrawRamp(), foreach(), if()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), DoStrictDefinitionFlocks(), CreateAndAddFlock(), if()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), foreach(), TransferCredit(), if()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), Visit(), CheckAccess(), ContainerAccessChecker()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, MissionGetSupply, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Sparks

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), Perpetuum.RequestHandlers.TechTree, using(), HandleRequest()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), if(), SetupEffect()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), InfoProperty(), Perpetuum.Items

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), CorporationApplication(), ToDictionary(), GetAllByCorporation()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), HighScore(), CreateHighScoreFromRecord(), if()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), ToString(), Perpetuum.Collections.Spatial

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_cache_reload_runs_outside_any_transaction(), Both_statements_run_and_in_order(), Perpetuum.Tests.Regression, The_recalculation_runs_inside_a_transaction()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), TimeoutException(), catch(), ArgumentOutOfRangeException()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, ToXml(), CreatePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), Perpetuum.Threading, AnonymousDisposable()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, ProductionLineList(), HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Perpetuum.Items.Templates, OnValidate(), Create()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DefaultLogEventFormatter, switch()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), _characterFactory(), CreateNewCharacter()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), return(), Perpetuum

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader, GetByPresence()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, if(), GetEnumerator(), foreach(), NotOfTypeHolder()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, if(), foreach(), OnBuild(), Perpetuum.Items.Templates

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), catch(), if(), SetStatus()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Get(), Perpetuum.Services.Sessions, Contains()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, for(), Perpetuum, return()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMultiQuery()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, HandleRequest(), MtProductPriceList(), Perpetuum.RequestHandlers

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), HandleRequest(), HandleRequest_old(), Perpetuum.RequestHandlers.Extensions

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, Add(), GetRandom()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfo

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationNameHistory

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRunning, HandleRequest()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView(), OnAddItemClick(), Perpetuum.AdminTool.Views

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), OnApplyingEffect(), if(), EffectModule()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailNewCount

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), TeleportToZoneObject, Perpetuum.RequestHandlers.Zone

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), return(), Perpetuum.AdminTool.Data

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), OnSelectedPickItemChanged(), Perpetuum.AdminTool.Packages

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, if()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadSeasonUsageAsync(), LoadAllPackagesAsync(), LoadPackageItemsAsync()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, GetByLevel(), BuildConstructionAmmoLoot(), return(), if()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), if(), CollectEnvironmentFromPosition(), for()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, if(), ExplosionRadiusProperty(), AddProperty(), MissileWeaponModule()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), if(), Effect(), OnRemoved()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), NewsCategory(), Perpetuum.RequestHandlers

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, DeleteByID(), Perpetuum.Items.Templates

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, DecorCategoryList, HandleRequest()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForgeQuery()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, ChannelSetPassword(), HandleRequest()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, foreach(), OnIsLoadingChanged(), catch(), if()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots(), DrawResultOnBitmap()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetThresholds(), Perpetuum.Robots.EquipmentSets, Init(), GetSetIdsForDefinition()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), if()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), WriteHarvestLogToSql(), HarvestLogHandler(), foreach()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, foreach(), if(), GetSuppliedItem(), ItemSupply()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), Perpetuum.Accounting.Characters, SetCharacter()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Update(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), foreach(), if()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockKill, HandleRequest()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionServerInfo()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, Execute(), ILayerAction

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, Perpetuum.RequestHandlers.Zone, ZoneServerMessage, HandleRequest()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultCorporations()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Factory(), Update(), Stop(), Perpetuum.Zones.Terrains

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, GetName(), Perpetuum.Zones.Terrains.Materials, ToMaterialType()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, StripPartRefKeys(), RawSqlChange(), Build()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, PinToString(), Roll()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, MassMailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Update(), Exit(), Enter()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MtProductsModule

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, Perpetuum.RequestHandlers, ServerMessage, HandleRequest()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, EnqueueAccount(), ILoginQueueService

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), SetPrimaryDwellTime(), InitSelector(), Perpetuum.Zones.NpcSystem.AI

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterClearHomeBase

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), GetEnumerator(), LazyDictionary(), Remove()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, GetCapacityInfo(), if(), ToDictionary(), IsEnoughCapacity()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), QuadTreeItem(), Perpetuum.Collections.Spatial

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, AllianceDescription, Perpetuum.Groups.Alliances, ToDictionary()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), MailEventReport(), if(), SendMail()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), foreach(), CleanExpiredThreats(), PseudoThreatManager()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, HandleRequest(), CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), Open.Nat.Upnp, GetNode()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AddProperty(), AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPrimaryLockedTileOrThrow(), if(), GetPlayerByCharacterId()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, ProxyBuilder(), Build(), Perpetuum.Builders

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.40
Nodes (5): Hostile.cs, CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging, return(), AddThreat()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), NotImplementedException(), GetNextPresence(), NpcReinforcements()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): MappingException.cs, if(), GetObjectData(), Open.Nat.Exceptions, ArgumentNullException()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), if(), ContainerHelper(), GetWithItems()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, HandleRequest(), Perpetuum.RequestHandlers

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionLog()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), IntrusionGetPauseTime, Perpetuum.RequestHandlers.Intrusion

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), Perpetuum.Groups.Gangs, if()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, Perpetuum.RequestHandlers, ZoneRemoveObject(), HandleRequest()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute(), if()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), ServerShutDown(), Perpetuum.RequestHandlers

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), IsHostile(), if(), CombatDrone()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), foreach(), Perpetuum.Zones.Scanning.Results, Build()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, if(), Perpetuum.EntityFramework, OnPropertyChanging(), Clear()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), if(), Open.Nat.Upnp

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), DeleteById(), CreateRobotFittingPresetFromRecord(), GetAll()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, Perpetuum.Robots.Fitting, DeleteById()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, for(), TestOne(), catch(), Perpetuum.Services.MissionEngine

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, ConsoleLogger()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), Start(), Perpetuum.Zones.Movements, foreach()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), foreach(), MiningLogHandler(), if()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, HandlePBSEvent(), Perpetuum.Zones.PBS, IPBSEventHandler

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, using()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), Behavior(), RemoteControlledDroneBehavior(), NeutralBehavior()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), AlarmStart, Perpetuum.RequestHandlers.Zone

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), HandleRequest()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, ProductionDataAccess(), GetDecalibration(), if(), foreach()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, ToDictionary(), EntityEnvironmentDescription

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), FleeAI(), foreach(), if()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldReactorStabilizerEffectGeneratorDeployer()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, NewItemRepository(), while(), using(), if()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, Combine(), PropertyModifierCollection()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, Activate(), EPBoost

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, ConsumeAmmo(), OnAction(), Perpetuum.Zones.PBS, if()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, GetArtifacts(), switch(), foreach(), Perpetuum.Zones.Artifacts.Repositories

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, if(), Node(), FreeRoamingPathFinder(), catch()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, foreach(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAll(), HandleRequest()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, using(), Extension(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), CanRefresh()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, foreach(), GenerateLoot(), ArtifactLootItems()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, ProximityProbeList(), HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, if(), Init()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceList

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetInvolvedCorporation(), SetCorporation(), SetItem()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, ContainsOrEquals(), ParentOf(), Perpetuum.AdminTool.Entities

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), SetupEffect(), Perpetuum.Modules

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), if(), SetupEffect()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), PerpetuumException()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarRentPrice

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, HandleRequest(), switch(), Perpetuum.RequestHandlers.Socials

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Robot, Perpetuum.Robots, GetOrThrow(), Build()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnNext(), OnDispose(), Create(), OnCompleted()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), VolunteerCEORepository(), GetAll(), if()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, CorporationCharacterInvite(), HandleRequest()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultList

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionData()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ExecuteAsync(), Perpetuum.AdminTool.Editing, ChangeApplier()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), GetCalibrationDefault(), GetResearchLevel(), foreach()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), PBSDeployer(), Perpetuum.Zones.PBS

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), ConvertTilesToList()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, Perpetuum.Services.Standing, ToDictionary()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, catch(), if(), Perpetuum.Data, OnCommited()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), if(), DoSummon(), SetStartCore()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnRepair(), if(), OnAction()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), EpForActivityLogger, Perpetuum.Accounting

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), ModuloBasedSelector(), Perpetuum.Selectors

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), IDiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Update(), Perpetuum.Timers, Reset(), if()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, if(), OnBuild(), ItemTemplate(), OnValidate()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, foreach(), GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), Perpetuum.Zones

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), ComputeDeleteChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), GetProbability(), OnAction(), OnTargetScanned()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, CompareTo()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), if(), Perpetuum.AdminTool.Entities, while()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), Perpetuum.AdminTool.Editing, RawSqlChange()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, OnPropertyChanging(), CalculateArmorByPercentage()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), CalculateValue(), Perpetuum.Units.UnitProperties

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, Check(), IArgument

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, ExtensionPoints, GetNominalExtensionPoints(), Perpetuum.Services.ExtensionService

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, DataRecordStepper(), Perpetuum.Data

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), Enlist(), if()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), if(), Get()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), action(), EnlistVolatile()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), while(), FlockRepository()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, GetRobotInfo(), if(), PerpetuumException()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, AppendPartStats(), foreach(), if()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, if(), GetAffectedTargetsRecursively(), ScorcherModule()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, OnFlushing(), Flush(), if()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), if(), SensorDampenerModule()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, CorePumpHandler(), if(), foreach()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), OnThreatUpdated(), Hostile()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), WriteLog(), if()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Decompress(), Perpetuum

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), if(), IntervalLayerSaver()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, RiftsModule, Load()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), InterlockedAddWithOverflowCheck(), ItemPropertyModifier()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), GameTimeService(), SendDayTimeNotification()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), AddEffectModifier(), if()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), Perpetuum.Tests.Integration.Infrastructure, catch()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, RobotInventoryTemplate(), Create(), OnValidate()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), ZoneMissionInProgress(), switch()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), Perpetuum.Items, AddError()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, if(), foreach(), RebuildAmmoPicks()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), PassableMapBuilder(), if()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, if(), PerpetuumException(), CharacterCreate()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), Equals(), if()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, TerraformableAltitude(), CalculateBarrier(), BarrierInfo()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, GetSpawnPosition()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), if(), ProductionDescription()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), if(), OnUnitVisibilityUpdated()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageUsageRow(), PackageRepository()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator, RandomWalkMineralNodeGenerator()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), OnIsLoadingChanged(), catch()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), CreateDeployableItem(), Perpetuum.Zones.Teleporting

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, Perpetuum.Services.Channels, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitLayer(), VisitOreLayer(), VisitMineralLayer()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels, CreateAndJoinChannel()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, LoadFromDb(), CharacterSocial(), if()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), PersistentArtifactGenerator(), if()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SendMessageToAll(), SeasonRepository(), if()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, if(), foreach(), return()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), if(), EnvironmentalEffectHandler()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.50
Nodes (4): Coin.cs, Coin(), CreateUniversalCoin(), CreateICSCoin()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IsInRange()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, if(), ToHumanTimeString(), Multiply()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), MineralScanResultBuilder(), for()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnAll(), SpawnRift()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), EscortCombatDroneAI(), if()

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, MobileWorldTeleport(), CheckDeploymentAndThrow(), if()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), SetGroundTypeWithCircle(), if()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, CoreRecharger, Perpetuum.Units

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, if(), TimeRange(), Equals()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), ApplyEffectToTargets(), SetupEffect()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), NewRobotRepository(), ChassisBonusRow()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, ReloadAsync(), catch(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), ApplyEffectModifiers(), if()

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), OnPropertyChanged(), if()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), if(), foreach()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, if(), SteamListAccounts(), CreateNewSteamAccount()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, ZoneCreateTeleportColumn, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), foreach(), Perpetuum.Robots

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, if(), PickAttributeLeg_Click(), PickAttributeInventory_Click()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, Perpetuum.Zones, StrongHoldZone()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, SparkRepository(), GetAll(), if()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), Update(), ProcessDecorator()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, DoConstruct(), CreateBeam(), ConstructionModule()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, Equals(), if(), TechTreeNode()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), IsInLineOfSight(), OnDebugLOS()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), VisitTerrainLock(), LockPacketBuilder()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, Perpetuum.Zones.LandMines, CanDeploy(), CreateDeployableItem()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), for(), RandomWalkableAroundPositionFinder()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, ZoneFixPBS, HandleRequest()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), if(), Equals()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), RandomMission(), CheckForBrokenLinks()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, if(), RobotTemplateUpdate(), PerpetuumException()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, new(), EXISTS(), COUNT()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), for(), foreach()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), Equals(), ToString()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), IndustrialTarget(), OnIndustrialValueUpdated()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), RoamingState(), foreach()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), if(), RebuildAvailableFields()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, ToXml(), Open.Nat.Upnp

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, CustomDictionary(), if(), foreach()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SupportModuleActivator()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), if(), GuardCombatDroneAI()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, OnPropertyChanged(), catch(), if()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), WriteLog(), RetreatCombatDroneAI()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), GetPropertyModifier(), Perpetuum.Items

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), if(), RawSqlChange()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), if(), Create()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, FindHostiles(), StationaryCombatAI(), if()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), Perpetuum.Zones.RemoteControl, if()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), HunterApproachAI(), if()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityFactory, IEntityServices

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, ProductionComponentCollector(), CollectProductionComponents(), Visit()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), if(), SensorJammerModule()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), RetreatIndustrialDroneAI(), WriteLog()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), WriteLog(), EscortIndustrialDroneAI()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), OnChanged(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, Perpetuum.RequestHandlers.Zone, NPCCheckCondition, HandleRequest()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, foreach(), if(), RefreshDerivedAsync()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), QueueSave(), if()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), foreach(), if()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), ExcavatorModule(), Perpetuum.Modules.EffectModules

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), MissionFilter(), if()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), Perpetuum.Accounting, GetByAccountTransactionType()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Warning(), Info()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), ReprocessSessionMember(), if()

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), if(), PickCalibrationAttribute_Click()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, return(), if(), HybridRobotBuilder()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, GetHashCode(), if(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), Visit(), UnitScanner()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, Perpetuum.RequestHandlers, HandleRequest()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, BaseReown(), ReownDefaultStructure(), if()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), WriteEnvironmentToSql(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), catch(), if()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, AutoMarketGatherRow, Perpetuum.AdminTool.AutoMarket

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, while(), Perpetuum.AdminTool.Templates, LoadAllAsync()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), CreateMessageToClient(), PerpetuumException()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, foreach(), ActiveAI(), if()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), if(), MobileStrongholdTeleport()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, Visit(), ContainerFinder(), if()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Perpetuum.Zones.Movements, Start()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, if(), BaseSetDockingRights()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2512 - "Entity (Community 2512)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, BasicPanelMode.cs, BasicPanelMode.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateField.cs, AggregateField.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum, Stubs.cs, Stubs.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum, AccessRoles.cs, AccessRoles.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): PreMadeChatMessageNames.cs, Perpetuum.Services.Channels, PreMadeChatMessageNames.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectCategory.cs, EffectCategory.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting.Characters, CharacterConstants.cs, CharacterConstants.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, BlockingFlags.cs, BlockingFlags.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs, ReadWriteRole.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, Perpetuum.Services.Channels, PresetChannelRoles.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, foreach(), if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2697 - "Entity (Community 2697)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, Perpetuum.AdminTool.NewRobot, NewBonusRow.cs

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, Perpetuum.Host.Requests, RequestHandlerFactory.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): HostState.cs, Perpetuum.Host, HostState.cs

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, StabilityBonusType.cs, StabilityBonusType.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): LockState.cs, Perpetuum.Zones.Locking, LockState.cs

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, BuildDeleteLeaderboardReward(), RawSqlChange()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Looting, LootContainerType.cs, LootContainerType.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2654 - "Entity (Community 2654)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, EntityComparer(), if()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, ProductionEnums.cs, Perpetuum.Services.ProductionEngine

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2487 - "File (Community 2487)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, CoreAcceptHandler.cs, CoreAcceptHandler.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs, TransportAssignmentEvent.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2726 - "Entity (Community 2726)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2725 - "Entity (Community 2725)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2715 - "Entity (Community 2715)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2743 - "Entity (Community 2743)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

