# Graph Report - src  (2026-08-17)

## Summary
- 20789 nodes · 35098 edges · 2740 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `IWeatherService` - 3 edges
2. `TrashItems` - 3 edges
3. `EquipmentSetRepository` - 3 edges
4. `EquipModule` - 3 edges
5. `SetItemName` - 3 edges
6. `RelocateItems` - 3 edges
7. `UnstackAmount` - 3 edges
8. `ILootItemRepository` - 3 edges
9. `LootItemRepository` - 3 edges
10. `ListContainer` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, TestMissions(), SpawnRelic(), SaveLayers(), RenameCorp(), GetLockedTileProperties(), FlagPlayerNameOffensive(), ShutdownCancel() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, WriteRobotComponent(), Visit(), WriteModule(), UnitEventHandler(), UnitEnterPacketBuilder(), OnEquipChange() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, CollectFetchSummary(), CollectDistanceReward(), CollectActiveCPRGDefinitions(), CalculateEp(), AddToSelectedTargets(), AddToSelectedPlantMinerals(), AddToSelectedMinerals() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckNickAndThrowIfFailed(), CheckLearnedExtension(), CheckNextAvailableUndockTimeAndThrowIfFailed(), AddToWallet(), AddExtensionPointsBoostAndLog(), RemoveFromCache(), ReloadContainerOnZoneAsync() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, SendEndProgressBar(), SendArtifactRadarBeam(), OnTileChanged(), OnPvpSupport(), OnRemovedFromZone(), Perpetuum.Players, OnUpdate() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, AcceptVisitor(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), CheckPrimaryQuantityAndThrow(), DrillMineralRandomTarget(), DealWithCPRGGenerators(), foreach() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, GetInfoDictionaryForMember(), GetHangar(), GetMaxmemberByCharacter(), GetMaximumRegisteredProbesAmount(), GetMemberRole(), GetMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, using(), Update(), TakeLoots(), SetType(), SetPinCode() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, DropLootFromSecondaryDefinition(), DrillMineralZoneTarget(), GetArtifactType(), foreach(), GetRange(), GetPosition() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Area(), for(), Decode(), Dispose(), if(), GenxyReader() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, catch(), CalculateBoostedExtensionPoint(), CalculateCurrentEp(), ExtensionSubscriptionStart(), EpForActivityLogEvent(), FreeLockedEp() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleDeployItem(), foreach(), HandleControlCommand(), Factory(), EnqueueLayerUpdates(), HandleGangDoodle(), HandleEnablePvp() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, LockUnitMissionTarget(), KillRandomTarget(), LootRandomTarget(), LootItemMissionTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetSlotExtensionBonus(), GetReserchKitMergePrice(), GetProductionLevel(), CalculateResultingPoints(), CalculateCPRGForgeTimeSeconds(), EndCalibrationProgramForge() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, GetCapsuleDefinitionByPBSObject(), GetFullLootFromBase(), GetDamagedLootFromBase(), OnPBSObjectDeployed(), LoadConnectionsFromSql(), OnPBSEggRemoved(), OnPBSEggDeployed() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, CorporationInviteInfo(), ContainsInvite(), CorporateInvites, using(), Update(), LoadCorporationMembersWithAnyRole() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetOwnerRefundMultiplier(), GetIntrusionStabilityLog(), GetMessageChangeLog(), GetIntrusionStabilityPublicLog(), OnUpdate(), Perpetuum.Zones.Intrusion, OnSAPTimeOut() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, CheckMineralAsPrimaryDefinition(), CheckIfLinksAreScaled(), CheckPrimaryQuantityAndThrow(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), GetArtifactFromPool(), FilterWork(), foreach() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, IsUpdateRunning(), InsuranceDelete(), IsFacilityExists(), QueryCPRGForge(), Refine(), Reprocess(), RemoveFacility() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, GetSuccessInfo(), GetRewardFee(), ForceComplete(), AdvanceTarget_Research(), AdvanceTarget_Prototype(), AdvanceTarget_ReachPosition(), AdvanceTarget_PopNpc() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, StartAsyncLog(), SetNextReinforceCounterIncreaseFromNow(), SetReinforceOffset(), SetReinforceCounter(), CalculateReinforceEnd(), AddToDictionary() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, GetRewardItems(), GetRewardByType(), GetStandingChanges(), GetLocationById(), GetLocation(), GetIssuerById(), GetLocationByEid() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_spawn_item(), Visit_MissionTarget_summon_npc_egg(), Visit_MissionTarget_submit_item(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_scan_container(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_use_itemsupply() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, InsertStatsForPeriod(), InsertVendorBuyOrder(), IsOnGammaZone(), PerpetuumException(), IsVisible(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, return(), PBSDockingBase(), Perpetuum.Zones.PBS.DockingBases, TrashMe(), TakeOver(), ToDictionary() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, DecreaseCore(), CheckAmmo(), CheckCore(), CreateFromCurrentAmmo(), Perpetuum.Modules, OnStateChanged() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, ToPointF(), ToDoubleString2D(), ToPoint(), OffsetInDirection(), Normalize(), IsWithinOrEqualRange(), GetEightNeighbours() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotComponents(), VisitRobotInventory(), UseItem(), ToDictionary(), UpdateVisibilityOf(), OnLockError(), OnDeleteFromDb() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, ResetTargetDictionaries(), PerpetuumException(), OnMissionFailure(), InitStaticInfos(), if(), InitSearchOrigin(), foreach() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, Perpetuum.Services.Sessions, OnReceived(), OnProcessOutputRawData(), OnRsaKeyReceived(), ISession, HandleRequest() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, Dispose(), Close(), GetByte(), GetBoolean(), for(), IndexOutOfRangeException() (+25 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, IsAnyNodeOutsideOfNetworkRange(), INotifyConnectionModified, IPBSConnectionHandler, RemoveAllConnections(), Perpetuum.Zones.PBS.Connections, ReadConnectionsFromSql() (+25 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, Translate(), SendObjectiveCompleteMail(), SendTierUnlockMail(), SendIntroMail(), SelectDailyPool(), SendActivationMailToOnlineCharacters() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, DrawMissionByLevels(), DrawMissionTargetLog(), DrawMissionTargetsOnGraphics(), CreateStructuresMap(), CreateSlopeBitmap(), CreatePlayersMap(), CreatePlantsMap() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, CopyMySecondaryDefinitionToTarget(), AddParametersToArchive(), CopyMyPrimaryDefinitionToTarget(), InsertMissionTargetForStructure(), GenerateName(), GetClone(), GenerateMyDictionary() (+24 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetLinesByCharacter(), Factory(), ExtractCalibrationProgram(), GetCalibrationTemplateDefinition(), CountLinesForCharacter(), CheckOwner(), LoadById() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, ShouldFlee(), SetGroup(), ProcessIndustrialTarget(), Position(), OnRemovedFromZone(), OnPropertyChanged(), OnEnterZone() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, AcceptVisitor(), if(), IConfigurablePortal, IDespawningPortal, DespawningTargettedPortal(), UseItem() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicContainer(), GetPublicContainerWithItems(), GetPublicCorporationHangarStorage(), GetDockingBaseDetails(), Exists(), GetCharacters() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): Mill.cs, GetMaterialExtensionBonus(), GetFacilityInfo(), GetLinesList(), Mill, GetTimeExtensionBonus(), LineStart(), GetSlotExtensionBonus() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, TryMarkIntroMailSent(), SetSeasonActive(), GetActivityRates(), EXISTS(), foreach(), Perpetuum.Services.Seasons, MarkLeaderboardDelivered() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, ReadUtf8String(), ReadToEnd(), ReadString(), ReadUShort(), AppendUInt64Array(), AppendPoint(), AppendPosition() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InformAllPlayers(), foreach(), if(), SetIntrusionOwnerAndPoints(), RefreshEffectBonus(), SendSiteInfoToOnlineCharacters(), SetDockingControlDetails() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnConnectionDeleted(), GetFacilityType(), if(), GetDebugInfo(), EnergyStateFactory(), GetConnectedDockingBase() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetShortenedProductionTime(), GetMaterialExtensionBonus(), GetPercentageFromAdditiveComponent(), GetProductionTimeSeconds(), GetTimeExtensionBonus(), GetStandingPoints(), GetStandingOfOwnerToCharacter() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, TransportAssignmentHistory(), PerpetuumException(), SubmitTransportAssignment(), RetrieveTransportAssignment(), Perpetuum.Services.MissionEngine.TransportAssignments, GetRunningTransportAssignmentWrapperEids(), ManualDeliverTransportAssignment() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, TeleportMissionTarget(), SpawnItemMissionTarget(), SubmitItemMissionTarget(), SummonNpcEggMissionTarget(), FetchItemMissionTarget(), DockInMissionTarget() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, OnLockError(), IsLocked(), LockHandler(), IsInLockingRange(), GetSecondaryLocks(), if() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, values(), UpdateQuantity(), GetByCharacter(), Get(), GetAllByDefinition(), GetAll() (+20 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, AddToFinishedMissions(), MissionTargetAdvancedAsync(), MissionTargetAdvanceById(), MissionTargetAdvanceByType(), MissionTargetAdvanced(), lock() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IPBSCorePump, if(), IPBSAcceptsCore, ICoreAcceptHandler, GetReinforceDetails(), FeedWithItems() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, HandleAuth(), CancelLogout(), catch(), Disconnect(), HandleLogout(), HandleClosingSocket(), HandleClientUpdate() (+19 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, StartVote(), SetVoteTopic(), RemoveMember(), SendInsuranceList(), PayOut(), Leave(), OnMemberRemoved() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, SendUpdateToAllPossibleMembers(), ProximityDeviceBase(), return(), Perpetuum.Zones.ProximityProbes, OnUpdateToDb(), OnUpdate(), OnInsertToDb() (+19 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RegisterCharacterToDocument(), Perpetuum.Groups.Corporations, OnDocumentTransfer(), if(), GetViewerByDocumentId(), GetSingleDocumentFromSql() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): Zone.cs, SetGang(), profiler(), RemoveUnit(), Perpetuum.Zones, OnUnitDead(), OnUnitUpdated(), Update() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, GetChannelByName(), GetBannedCharacters(), GetAllChannels(), DiscordPinnableMessage(), DiscordPayload, CreateChannel(), DeleteChannel() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Container.cs, SetItemName(), RemoveItemFromTree(), SelectDamagedItems(), RemoveChild(), PerpetuumException(), RebuildTree(), IsLogging() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, ToDictionary(), UpdateEntry(), GetNewBulletinEntries(), GetBulletinList(), GetEntryOwner(), InsertEntry() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, GenxyConverter(), CreateDoubleConverter(), Deserialize(), ConvertIntList(), ConvertGenxyString(), ConvertDictionary(), ConvertExpandoObject() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Character.cs, Get(), DeleteAllSpentPoints(), Equals(), Character(), RemoveAccountIdFromCache(), LogTransaction(), PerpetuumException() (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, if(), GetSlotExtensionBonus(), GetTimeExtensionBonus(), GetFacilityInfo(), foreach(), GetAdditiveComponentForMaterial() (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SAP.cs, IncrementNpcScore(), GetWinnerCorporationEid(), GetWinnerCorporation(), GetPlayersWithScore(), GetPlayerScore(), GetPlayerInfo(), AddToZone() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, TryWithdrawCredit(), WriteLog(), PerpetuumException(), IProductionInProgressRepository, Perpetuum.Services.ProductionEngine, LoadReservedItems(), HasAccess() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, CopyZoneInfo(), PerpetuumException(), if(), Log(), LookUpSecondaryDefinition(), GetDefinitionFromMissionItemsPool(), ScalePlantFruitAmount() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, if(), HandleBossOutpostDeath(), GetHashCode(), GetNextSpawnTime(), HandleBossOutpostAggro(), OnDeAggro() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, BuildSeasonScript(), ApplyTimeText(), Back(), AddTierRow(), OnEndTimeChanged(), _onComplete(), Next() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): Entity.cs, GetOrLoadParentEntity(), EnlistTransaction(), ClearChildren(), GetFullTree(), OnDynamicPropertiesUpdated(), OnCommitedTransaction(), LoadParentEntity() (+17 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, PerpetuumException(), Perpetuum.Services.MissionEngine.AdministratorObjects, RemoveMissionInProgress(), ResetMissionInProgressCollector(), FindMissionInProgressByMissionGuid(), DecreaseBonus(), Factory() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfGreater_throws_only_when_strictly_greater(), ThrowIfGreaterOrEqual_throws_at_and_above_the_comparer(), ThrowIfLess_throws_only_when_strictly_less(), ThrowIfError_passes_NoError_through_and_throws_on_anything_else(), ThrowIfEqual_throws_on_equality_and_returns_the_value_otherwise() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, UpdatePrimaryTarget(), ToRetreatIndustrialDroneAI(), UpdateIndustrialTarget(), Update(), Perpetuum.Zones.NpcSystem.AI, if() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, SaveGeneral(), RemoveLeaderboardReward(), return(), RemoveObjective(), RemoveTier(), AddLeaderboardReward(), Activate() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnConnectionCreated(), ModifyConstructionLevel(), OnDead(), OnConnectionDeleted(), TakeOver(), SetReinforceHandler() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, Factory(), FullMapScan(), GetInfoDictionary(), CorrectZone(), ScanZone(), ProcessPlants() (+16 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, Initialize(), GetSlotFlagMask(), GetPropertyModifier(), GetOrThrow(), CanChangeModule(), AcceptVisitor(), AddChild() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, UnBan(), GetAllChannels(), DeleteChannel(), Announcement(), CreateChannel(), LeaveChannel() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, CheckElapsed(), FindSpawnPosition(), Enter(), DoSpawning(), Exit(), NullRoamingState() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, CleanUpOneSpot(), DrawEllipseOnPoint(), DrawResultOnBitmap(), FillEllipseOnPoint(), while(), SaveInfoAsync() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, CheckAccuracy(), AcceptVisitor(), AddProperty(), WeaponModule(), GetCleanDamages(), DoDamageToPosition() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, ResetMissionHandler(), MissionNew(), MissionUpdateOnTileChange(), Perpetuum.Services.MissionEngine, IsMissionTargetLoadedForPositionAndDefinition(), HasAnyCachedTarget(), GetTargetsForMissionStructure() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetMyOpenVotes(), GetVote(), GetVoteEntries(), GetVotesByGroup(), VoteHandler, Vote() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, BuildCombatModuleActivators(), FindNewAttackPosition(), FillModuleActivators(), Enter(), GetValidLocks(), GetPrimaryHostile(), foreach() (+15 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, GetNearestMineralPosition(), for(), GetMaxAmount(), GetHashCode(), DecreaseValue(), if() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, StartResearch(), GetAdditiveComponent(), CalculateNominalResearchTimeSeconds(), CancelProduction(), CreateWithRandomEID(), EndProduction(), ReturnReservedItems() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, CancelProduction(), AddFacilityToCache(), AddToRunningProductions(), ProductionProcessor(), ProcessProductionsAsync(), PerpetuumException(), LoadProductionsInProgress() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.09
Nodes (22): Player.cs, SendError(), SetCombatState(), SaveCombatLog(), ResurrectAndLoseCargo(), DockToBase(), ApplySelfTeleportEnablerEffect(), ApplyPvPEffect() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), InsuranceList(), GetInsurancePrice(), GetInsuranceState(), InsuranceInfoRecordToDictionary(), RemoveAll(), LoadInsurancePrices() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GetLock(), AcceptVisitor(), ForceUpdate(), GetBeamType(), GenerateHeat(), Perpetuum.Modules, OnAction() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, switch(), SetHangarAccess(), Perpetuum.Groups.Corporations, SetLogging(), ReloadItems(), ToDictionary(), using() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), PostCoreSubtract(), ToDictionary(), return(), ApplyEffect(), Perpetuum.Zones.PBS.EffectNodes, OnUpdateToDb() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, Perpetuum.Services.MarketEngine, select(), InsertAveragePrice(), MarketHandler(), in(), HandleGetWorldAveragePriceByTrades() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), switch(), TerrainUpdateMonitor(), TerrainUpdateInfo(), Dispose(), AreaUpdateInfo() (+14 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, GetWallet(), GetEPData(), GetLockedEpByAccount(), GetEpForActivityHistory(), GetTransactionHistory(), Perpetuum.Accounting (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickAttributeHead_Click(), PickAttributeChassis_Click(), Perpetuum.AdminTool.Views, NewRobotDialog(), InitializeComponent(), PickPrototypeCategory_Click() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, AddToDictionary(), RemoveFromZone(), TakeOver(), using(), ModifyConstructionLevel(), IsNodeOrphaned(), IsConstructionUp() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, if(), GetMissionById(), foreach(), GetAmountPerCycleByMineralDefinition(), GetPeriodicMissions(), CollectRandomMissionsByLocation(), CheckSuccessAndFailMissions() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, CollectPackageItemDefsAsync(), AddPackagesMergeAsync(), AddSeasonMergeAsync(), AddTiersAsync(), AddObjectivesAsync(), AddEquipmentSetMembersAsync() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpCoreUserNodeState(), VisitEnergyState(), VisitWarmUpState(), VisitActiveState(), WarmUpRawCoreState(), Perpetuum.Zones.PBS, IEnergyState (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, AddDirectThreat(), AddEffectsDebugInfo(), AddThreat(), GetBlockingRadiusOrDefault(), IsPlayer(), KillAll(), Perpetuum.Units (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): Item.cs, return(), OnPropertyChanged(), Perpetuum.Items, PropertyModifierCollectionFactory(), Item, GetOrThrow(), Initialize() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_find_artifact(), PerpetuumException(), Visit_MissionTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_scan_mineral() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetMaterialTypeAtPosition(), GetPlantPositionsInArea(), GetRandomIslandPosition(), GetMineralLayerOrThrow(), UpdateNatureCube(), PutPlant(), Perpetuum.Zones.Terrains (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, Logout(), InitializeLookupsAsync(), foreach(), EquipmentSetRepository(), Perpetuum.AdminTool.ViewModels, OnCurrentModeChanged(), OpenSettings() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, RemoveCollector(), LoadMissionBonuses(), MissionAdministrator(), MissionExpireCycle(), using(), UpdateExpiredBonus(), UpdateExpiredMissions() (+13 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): Channel.cs, SetTopic(), SetMember(), SetPassword(), SetId(), CheckRoleAndThrowIfFailed(), CheckPasswordAndThrowIfMismatch(), SendAddMemberToAll() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, SubscribeLockEvents(), UnsubscribeLockEvents(), GetSecondaryLocks(), GetLockPackets(), GetLocks(), GetPrimaryLock() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, OnEnterZone(), LockHostile(), ModifyConstructionLevel(), OnDead(), Perpetuum.Zones.PBS.Turrets, SendNodeUpdate(), OnUpdateToDb() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, GenerateMissionAtLocationReport(), ForEachTargetDoSomethingByType(), Exception(), FindIndustrialMissionGuidWithConditions(), FindMissionOwnerByGuid(), ArgumentOutOfRangeException(), using() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), IsValidAttackPosition(), foreach(), IsAttackable(), GetPrimaryUnitLock(), FillModuleActivators(), Enter() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), ToString(), CashInOnSubmit(), RetrieveToBasePublicContainer(), Perpetuum.Services.MissionEngine.TransportAssignments, PayOutReward(), PerpetuumException() (+12 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): Mission.cs, GetPossibleSuccessorMissionIds(), GetTypeRelatedExtensionBonus(), GetMissionAverageSeconds(), Init(), CheckPeriodicMissions(), AcceptVisitor(), CheckConsistency() (+11 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, UseRemoteChannel(), while(), Update(), ProcessReleasedChannels(), ReleaseRemoteChannel(), ProcessNewChannels() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, Perpetuum.Services.MarketEngine, InsertGammaPlasmaOrders(), Init(), MarketHelper(), LoadDefaultMarketsToDictionary(), RemoveAll() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, CheckRangeToOtherBases(), InsertPBSLog(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), if(), foreach(), DropLootToZoneFromBaseItems() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnEnterZone(), OnConnectionCreated(), OnDead(), OnConnectionDeleted(), TryCollectCoreConsumption(), return(), PBSActiveObjectAction() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, FieldContainer(), Build(), CanRemoveIfEmpty(), AddLoot(), SendPacketToLooters() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, AddProperty(), AcceptVisitor(), DoHarvesting(), ConsumeAmmo(), catch(), CreateBeam() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, DoChange(), EquipChange(), CheckPlayerState(), CheckPvpState(), CheckContainer(), CheckActiveModules() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), UnpackMany(), CheckEnablerExtensionsAndThrowIfFailed(), foreach(), GetCharacter(), GetOwnerAsCharacter() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CheckKillDistance(), action(), GetPlantInfo(), GetBlockInfo(), foreach(), GetNewPlantRule(), return() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BDecryptTicket(), Perpetuum.Services.Steam, ISteamManager, if(), GetSteamIdAsString(), GetSteamId() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, UpnpNatDevice(), Touch(), ToString(), UnregisterMapping(), catch(), GetGenericMappingAsync() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToClient(), SendToOnlineCharacters(), SendToCharacters(), while(), MessageSender(), lock() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToDictionary(), RemoveMember(), SetMember(), Perpetuum.Groups.Gangs, GetGangData(), Gang() (+11 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, RemoveNode(), OnNodeUpdated(), OnNodeExpired(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNode(), IsNPCSpawningOre(), LoadMineralNodes() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, ExportAsync(), AddTechTreeAsync(), AddTechTreeNodePricesAsync(), AddPrototypesAsync(), AddBeamAssignmentAsync(), AddAggregateValuesAsync() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Add(), Update(), Get(), Delete(), DeleteAll() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), ToString(), ReadAllBytes(), ReadAllLines(), ReadAllText(), CreatePath() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, ApplyDespawnEffect(), UnitDespawnHelper(), Update(), UnitDespawnStrategy(), if(), Create() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, MissionBonus(), if(), Init(), GetKey(), ToDictionary(), SaveToDb() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, DoDespawnAction(), ApplyDespawn(), Perpetuum.Services.Strongholds, SendEntryMessage(), SendMessage(), SendRemovalMessage() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SaveAsync(), Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), OnCloneLegChanged(), OnCloneHeadChanged(), NewRobotDialogViewModel(), nameof() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): Npc.cs, OnEnterZone(), IsHostileFor(), HandleNpcDeadAsync(), OnDead(), UpdateUnitVisibility(), return(), ShouldFlee() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, Clear(), Check(), HealPlant(), ClearGroundType(), Equals(), GetHealthRatio() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, OnPresenceExpired(), Perpetuum.Services.MissionEngine.MissionTargets, OnTargetComplete(), Log(), IsInSameGang(), IsEveryNTurn(), GetAttachedDisplayOrderForNpc() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, AddConfigs(), OnPresenceExpired(), InterzoneGroup(), Init(), IsSpawned(), if() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithWinnerCorp(), StabilityAffectBuilder(), IsSystemGenerated(), if(), Perpetuum.Services.EventServices.EventMessages (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Enter(), BaseAI(), GetPrimaryTerrainLock(), Perpetuum.Zones.NpcSystem.AI, if(), foreach() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, while(), ToInt(), ToFixedFloat(), ToByte(), ToBool(), LinearInterpolate(), LimitWithFalloff() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, BuildChatAnnouncement(), Abbreviate(), UpdateState(), WriteNPCStateAnnouncerLog(), SapStateAnnouncer(), IsUpdatable() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WrapToResult(), WithException(), ToCharacter(), ToOnlineCharacters(), ToClient(), WithEmpty(), Factory() (+10 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, RemoteControllerModule(), if(), InitBandwidthHandler(), Perpetuum.Modules, OnAction(), AddProperty() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Market.cs, InsertVendorSellOrder(), Market(), MarketTaxHelper(), IsPlayerControlledMarketTax(), if(), ForceInsertAveragePrice(), GetTaxChangeLogger() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), FindSupportPosition(), Enter(), Exit(), FindNewSupportPositionAsync(), ToAggressorAI(), ScoreCandidate() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, GetSlopeFromBuffer(), ITerraformingOperation, CheckOneTileForSlope(), CalculateBufferOffset(), CalculateSlopeByAltitude() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, CollectStandingChanges(), CalculateEstimation(), CalculateFinalReward(), CalculateReward(), CalculateAllRewards(), if() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ToWarmUpState(), WarmUpCycleWork(), WriteLog(), GetKickStartCoreRatio(), DelayedStartState(), GetCoreDemand(), Enter() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, UsedImplicitlyAttribute(), StringFormatMethodAttribute(), PublicAPIAttribute(), Perpetuum, NotifyPropertyChangedInvocatorAttribute(), PathReferenceAttribute() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleSparkTeleportDevice(), HandleRequest(), HandleServerWideEpBooster(), HandleRespecToken(), UseLotteryItem(), using() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, IsEmpty(), GetAll(), if(), GetByDefinition(), DeleteAll() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, if(), GetMaterialExtensionBonus(), GetRepairRatio(), GetRepairPrice(), GetDockingBase(), foreach() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, GetFirstLevelChildrenByOwner(), GetFirstLevelChildrenByCategoryflags(), GetChildrenCount(), GetChildByDefinition(), GetFirstLevelChildren_(), LoadByOwner() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, for(), AStarLimited(), Backtrace(), CompareTo(), FindPath(), AStarFinder() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, SearchForAvailableComponents(), ProductionLogList(), Perpetuum.Services.ProductionEngine, ProductionLogInsert(), ProcessComponentRequirement(), LoadFacilityEidsFromActiveZones(), InsertComponentToSql() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): Container.cs, Save(), RemoveItemOrThrow(), RemoveItem(), return(), RelocateItems(), CreateAndAddItem(), catch() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, MatchesFilter(), OnFilterTextChanged(), OnSelectedCategoryNodeChanged(), OnIsLoadingChanged(), TryAddNew(), TranslatedName(), ExportEntityAsync() (+9 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, ReadAllText(), Perpetuum.IO, ReadAllBytes(), ReadAllLines(), WriteAllLines(), Exists() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Init(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_find_artifact(), Visit_MissionTarget_RND_fetch_item(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_scan_mineral() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, HasFlag(), LogInfo(), LogWarn(), LogError(), GetXmlElementText(), ContainsIgnoreCase(), CancelAfter() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, ToDictionary(), PerpetuumException(), SetRandomName(), SetAllowDelete(), SetItemName(), CheckSubmitConditionsAndThrowIfFailed(), AcceptVisitor() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextInt(), NextByte(), NextBytes(), NextDouble(), NextFloat(), Perpetuum (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, if(), DynamicPresenceExtended(), ExpiringPresence(), foreach(), ResetDynamicDespawnTimer(), OnUpdate() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, if(), foreach(), GenerateHeat(), for(), while(), OnGathererMaterial() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, catch(), AbortMissionByRequest(), Update(), ServerAddsParticipant(), RunningMissionList(), SendRunningMissionListAsync() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout(), ReferenceEquals(), RemoveExpiredOrphansFromZone(), RemoveFromZone(), PopulateNewSessionlessPlayers(), if() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, if(), Create(), LootItemBuilder(), LootItem(), SetRepackaged() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, foreach(), DrawStringTopLeft(), DrawPassableInGreen(), for(), DrawPixels(), if(), RegisterCreator() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): Flock.cs, FlockFactory(), for(), OnMemberDead(), GetSpawnPosition(), GetHomePosition(), GetBehavior(), ToString() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo(), LoadFlockLootInfosFromDb(), LoadIntrusionLootInfos(), LoadNpcLootInfosFromDb(), foreach() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableByType(), SetFindRadius(), SetSelectableSpotAmount(), switch(), GetAmountByType(), CountSelectableSpots(), CreateFromSpot() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidatePlants(), ValidateTile(), SetBlockInfo(), KillOnDistance(), NatureCube(), RenewMaterial(), Check() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUnitLockStateChanged(), IsHostileFor(), OnBeforeRemovedFromZone(), IsHostile(), SetTurretType(), OnUpdate() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, Perpetuum.Modules, GenerateHeat(), OnGathererMaterial(), OnAction(), CreateBeam(), catch(), CalculateEp() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, Perpetuum.Zones.RemoteControl, SentryTurret(), UpdateUnitVisibility(), OnUpdate(), OnAggression(), IsHostilePlayer() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CleanupAllAttackers(), CheckMessage(), CheckReinforcements(), CheckState(), GetActiveReinforcments(), FindSpawnPosition() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Perpetuum.Services.MarketEngine, MarketOrder(), PayBackBuyOrder(), IsModifyTimeValid(), GetValidModifyInfo(), if() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, OnUpdate(), OnConnectionDeleted(), if(), OnEnterZone(), Exit(), CollectCoreConsumption() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), SetRegistration(), UpdateValidUntil(), UpdateOwnerToSql(), IsRegistered(), Delete(), GetRegisteredMembers() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, Update(), RollNextSpawnTime(), Stop(), Start(), Perpetuum.Services.Relics.RelicManagers, GetNextRelicType() (+8 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, lock(), GetSlopeFromBuffer(), foreach(), HandleRequest_real(), HandleRequest(), CalculateSlopeByAltitude(), for() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, if(), GetNextWeather(), GetRandomWeather(), GetCurrentWeather(), WeatherService(), WeatherInfo() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Send(), PutInt(), Perpetuum.Zones, Reset(), if(), Packet() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateObjective(), BuildUpdateTier(), Perpetuum.AdminTool.Seasons, BuildUpsertActivityRate(), BuildUpdateLeaderboardReward(), BuildInsertLeaderboardReward(), BuildUpdate() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnRowPropertyChanged(), OnSelectedRowChanged(), OnFilterTextChanged(), MatchesFilter(), TryAddNew(), SuggestNextPresenceId(), catch() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, Dispose(), WriteDecimal(), WriteArray(), ToString(), writeAction(), WritePosition(), WriteFloatBytes() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, SapAttackerSpawner(), CheckMessage(), GetActiveReinforcments(), GetNextWave(), GetHomePos() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, GetEffectsByCategory(), GetEffectByToken(), EffectPropertyUpdateHelper, ContainsOrPending(), RemoveEffectByToken(), Perpetuum.Zones.Effects, ProcessExpiredEffects() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithRadius(), WithRadiusModifier(), WithTargetSelector(), WithPropertyModifiers(), Perpetuum.Zones.Effects, EnableModifiers(), Factory() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ApplyTeleportCooldownEffect(), CheckDeploymentAndThrow(), if(), GetTeleportDescriptions(), ToDictionary(), SetDespawnTime() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, UpdateSinkWarning(), ReloadAsync(), RecalculateNowAsync(), OnIsRecalculatingChanged(), QueueSave(), Perpetuum.AdminTool.ViewModels (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), Perpetuum, exceptionFactory(), Guard(), ThrowIfNullOrEmpty(), ThrowIfError() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.13
Nodes (15): Gate.cs, AcceptVisitor(), UseItem(), OnEnterZone(), IsHostileFor(), OnDamageTaken(), IsVisible(), Save() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, return(), RemoveSpecialCharacters(), Perpetuum, IsIPv4(), IsEmail(), IsNickAllowedForPlayers() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetUnlockedSpark(), DeactivateSpark(), GetActiveSparkId(), GetSpark(), UnlockedSpark(), ActivateSpark(), SendSparksList() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, OnSelectedRowChanged(), ExportTemplateAsync(), OnFilterTextChanged(), MatchesFilter(), OnIsLoadingChanged(), Save(), ReloadAsync() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, BuildChatAnnouncement(), Abbreviate(), GetNpcDef(), BuildTopicFromState(), foreach(), for(), Perpetuum.Services.EventServices.EventProcessors (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, RobotTemplatesView(), while(), OnNewClick(), InitializeComponent(), OnDiscardClick(), OnDeleteClick() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, The_driver_really_does_reject_the_installer_string(), Perpetuum.Tests.Unit, Keywords_that_still_carry_meaning_are_reported_too(), Keyword_matching_ignores_case(), Every_rejected_keyword_is_reported_in_one_pass(), A_keyword_no_list_could_have_predicted_is_reported() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitServiceFactory(), IZoneUnitService, GetAll(), if(), AddUserUnit(), RemoveUserUnit() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), if(), foreach(), LoadFlocks(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), GetFirstLevelChildren_(), while(), LoadStatsAsync() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, AcceptVisitor(), switch(), OnAction(), OnError(), Perpetuum.Modules, if() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, SetAll(), Set(), return(), Perpetuum.Zones.Terrains, if(), for() (+7 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, catch(), Perpetuum.Services.Relics, RollNextSpawnTime(), Stop(), MakeRelic(), Start(), IsSpawnTooClose() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), LoadDefinitionConfigs(), Init(), LoadAll(), GetEnablerAndRequiredExtensions(), GetAll() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, CreateSparkTeleport(), GetSparkTeleportDescriptionInfos(), GetCostFromDescriptions(), GetMaxSparkTeleportCount(), GetCostFromSparkTeleports(), SparkTeleportHelper() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadActivityRatesAsync(), LoadActiveLast7DaysAsync(), Perpetuum.AdminTool.Seasons, LoadObjectiveCompletionAsync(), LoadAvgPointsPerDayAsync(), LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, ApplyEffect(), AddProperty(), GetTargetsByPosition(), CheckDeploymentAndThrow(), foreach(), FieldStealthEffectGenerator() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, GetLifeSpan(), BuildAndAddToZone(), AbstractRelic, RemoveFromZone(), OnRemovedFromZone(), OnUpdate(), Perpetuum.Services.Relics (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, Perpetuum.Services.MissionEngine, InsertChunk(), MissionResolveTester(), LoadTerminalPositions(), while(), if() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, AddPBSBase(), if(), Perpetuum.Services.ProductionEngine, ProductionManager(), PBSFacilityConnected(), Stop() (+7 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, GangManager(), DisbandGang(), ChangeLeader(), Finish(), CreateGang(), SetRole() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, InitCollection(), if(), CanApplyEffect(), GetEffects(), foreach(), AddEffect() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, return(), Perpetuum.Groups.Alliances, PrivateAlliance, DefaultAlliance, Create(), LoadCorporationsFromDb() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, for(), Delete(), AcceptVisitor(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, SerializeSlots(), ToInt(), while(), RobotTemplateEditorViewModel(), TrySerialize(), OnChassisDefinitionChanged(), OnLegDefinitionChanged() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, var(), SeasonStatus(), SeasonInfo(), SeasonCreate(), SeasonForceEnd(), SeasonAddTier(), SeasonDeactivate() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, EscalatingFlocksReader, if(), IEscalatingPresenceFlockSelector, Init(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IEscalatingFlocksReader (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, TryAddNew(), SuggestNextDefinition(), OnRowPropertyChanged(), catch(), MatchesFilter(), NpcLootViewModel(), OnFilterTextChanged() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, A_null_parameter_value_is_sent_as_DBNull(), Db_Query_with_command_text_is_the_same_as_setting_it_afterwards(), The_default_timeout_is_thirty_seconds(), The_command_type_is_inferred_from_whether_the_text_contains_a_space(), Timeout_is_propagated_to_the_command(), Execute_returns_one_record_per_row() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, switch(), PerpetuumException(), Perpetuum.Modules.Terraforming, OnAction(), SimpleTileTerraformingOperation(), LevelTerraformingOperation() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetNonRedeemedCampaignIds(), CreateItems(), GetAll(), GetMyRedeemableItems(), GetGoodiePacks(), ToDictionary(), Perpetuum.Services.Relay (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): Area.cs, Point(), Perpetuum, ToString(), Position(), IntersectsWith(), GetPositions(), FromRectangle() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, GetSummonerPlayer(), Init(), OnUpdate(), if(), foreach() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, TryGetStanding(), Remove(), ReloadStandingForCharacter(), ToDictionary(), StandingInfo(), Init(), CreateStandingsHolder() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, if(), SeasonRepository(), using(), ObjectiveCompletionRow(), LeaderboardEntryRow(), INSERT(), for() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, FindPathAsync(), FindPath(), OnPathFinderDebug(), PathFinderDebugHandler(), PathFinderNode(), OnProcessNode() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetPosition(), CreateRelicSpawnInfoFromRecord(), GetAll(), RelicSpawnInfoRepository(), RelicSpawnInfoReader(), Position() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, Factory(), Build(), SetActive(), Perpetuum.Zones.Teleporting, SetDescription(), SetId(), SelectTypeByZones() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Get(), ChannelMemberRepository, GetAllByCharacter(), GetAllChannelNamesByCharacter(), Delete(), Perpetuum.Services.Channels (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), SelectScreenFriendly(), IsValidCoverPosition(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Point(), IsAtScreenTarget() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): Egg.cs, SendBeamToPlayer(), Perpetuum.Zones.Eggs, RemoveFromZone(), OnUpdate(), EndProgressBar(), RemoveSummoner(), StartProgressBar() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, ToString(), GetByName(), if(), GetOrThrow(), ToDictionary(), Perpetuum.EntityFramework (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnVmPropertyChanged(), TranslationsView(), OnRemoveSelectedClick(), OnAddLanguageClick(), OnLanguagesChanged() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, foreach(), GetPublicContainer(), GetItemShop(), GetProductionFacilities(), GetMarket(), GetDockingBase(), GetTrainingDockingBase() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, GetFreelancerCorporation(), if(), IsFreelancerCorporation(), GetDockingBaseEid(), DefaultCorporation() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, WarmUpEnergyState(), OnEffectRemoved(), SaveToDb(), RemoveCurrentEffect(), ActiveWork(), ActiveEnergyState(), OnApplyEffect() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, IsKeepOutMaterial(), GenerateNoise(), Generate(), IsInRangeOfBaseOrTeleports(), FindStartPosition(), switch(), KeepOutDist() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, InvalidOperationException(), Perpetuum.Bootstrapper, GetContainer(), Init(), WaitForStop(), WriteCommandsToFile(), using() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, CreateFromRecord(), MoveToFolderById(), values(), Perpetuum.Zones.Scanning.Results, InsertOrThrow(), Factory() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, SaveAll(), TryAddNew(), ResolveTemplateName(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), ResolveEntityName(), RemoveSelected() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetPropertyModifier(), CalculateCleanDamages(), AddProperty(), GetCleanDamages(), GetExplosionRadius(), UpdateCleanDamages() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetFaction(), GetByIDFromDB(), CreateRelicInfoFromRecord(), GetByNameFromDB(), GetEP(), SetPosition() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, GenerateName(), catch(), FieldTerminal(), AcceptVisitor(), ToDictionary(), Perpetuum.Units.FieldTerminals (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, CreateSet(), AddMember(), AddThreshold(), Perpetuum.AdminTool.ViewModels, EquipmentSetsViewModel(), LoadSetDetailAsync(), OnThresholdPropertyChanged() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DrawDecorEnvironment(), IDecorHandler, DecorObjectsToDictionary(), DeleteDecor(), DeleteDecorSql(), SpreadDecorDelete() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, CreateStandingInfoFromRecord(), Delete(), StandingRepository, Perpetuum.Services.Standing, StandingInfo(), InsertStandingLog() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, CreateAndAddFlock(), ClearFlocks(), IGrowingPresence, GrowingPresence(), if(), for() (+6 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), GetHomePos(), GetNextWave(), HandleMessage(), NpcSpawnEventHandler(), foreach(), CheckState() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, StartSending(), ReceiveCallback(), Perpetuum.Network, Send(), switch(), OnProcessOutputRawData(), OnProcessOutputPacketData() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, Perpetuum.Zones, SendBeamsToPlayer(), if(), foreach(), builderAction(), for() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, SetupEffect(), RemoteCommandTranslatorModule(), AcceptVisitor(), OnApplyingEffect(), ItemPropertyModifier(), if() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, Perpetuum.AdminTool.AutoMarket, LoadOrdersAsync(), LoadNicFlowAsync(), LoadTradeListAsync(), LoadPricingTraceAsync(), LoadDerivedMaterialsAsync(), foreach() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RemoveBasketItem(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), QueueSaveBasketItem(), EconomyMarketHealthViewModel() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, UpdateCorporation(), Perpetuum.Zones, IsValidPosition(), ToWorldPosition(), IsTerrainConditionsMatchInRange(), ILayerFileIO, DoAoeDamage() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetTargetFromConfig(), ToDictionary(), ToString(), if(), CheckTargetForForgeAndThrowIfFailed() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, catch(), ReloadAsync(), SaveAll(), TryAddNew(), ResolveSpawnName(), RemoveSelected(), PresencesViewModel() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, switch(), TrainingExitStrategy(), if(), CreateRewardItems(), Factory() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, AddBodyPullThreat(), if(), RecalculateMaxCombatRange(), LookingForHostiles(), foreach(), CallingForHelp(), RemovePseudoThreat() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, RemoveItem(), Perpetuum.AdminTool.ViewModels, SaveNewPackage(), PackagesViewModel(), LoadSelectedDetailAsync(), NewPackage(), OnSelectedPackageChanged() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToString(), UpdateUsedComponents(), ToDictionary(), SearchForAvailableComponents(), SpawnRequiredComponentsAdmin(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, ExecuteNonQuery(), Cancel(), Contains(), CreateParameter(), Dispose(), Perpetuum.Tests.Fakes.Data (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, IsAllianceDefault(), LoadAll(), GetPureCorpsByAlliance(), LoadCorporationInfo(), LoadAllianceRaces(), GetPureCorporationFromAllianceByPostFix(), GetAllianceName() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StartShutdown(), Perpetuum.Host, Shutdown(), SendToAll(), SendStateToAll(), StopShutDown() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Perpetuum.Zones.Terrains.Materials.Minerals, Update(), MineralNodeRepository(), NullMineralNodeRepository, Insert() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, Perpetuum.Groups.Alliances, switch(), IsAnyRole(), return(), AllianceRoleHistory(), GetAllianceEidByFractionString() (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SpreadDecorChanges(), SpreadDecorDelete(), DeleteDecorSql(), DecorObjectsToDictionary(), DeleteDecor(), Perpetuum.Zones.Decors (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetFirstLevelChildrenByCategoryflags(), GetChildrenCount(), GetChildByDefinition(), CreateEntityFromRecord(), LoadRawTree(), LoadByOwner(), Insert() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, while(), return(), LoadMarketDataAsync(), LoadPriceIndexAsync(), Perpetuum.AdminTool.Economy, LoadVelocityAsync() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, if(), switch(), Perpetuum.Services.MissionEngine, foreach(), Start(), DoBeams() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), IsWithinRangeOf2D(), Position(), TotalDistance2D(), Point(), if(), Equals() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, RunAction(), catch(), lock(), if(), ProcessLayerActions(), Perpetuum.Zones.Terrains.Materials.Minerals (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, TerrainUpdateNotifier(), UpdateGrid(), UpdateHolderCell(), Update(), if(), foreach() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, SeedTranslations(), SaveAsync(), CanSave(), BuildSummary(), Cancel(), OnCloneSourceChanged() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): Area.cs, Intersect(), for(), FromRadius(), Equals(), if(), Union(), SqrDistance() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SendMessageToAll(), HandleLocalRequest(), foreach(), if(), LockOrUnlockZoneLayers(), CheckRequiredArgLength(), catch() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, switch(), if(), AddOverheatEffect(), Decrease(), ProcessOverheat(), ItemPropertyModifier() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, switch(), OnSessionRsaKeyReceived(), Remove(), Perpetuum.Services.Sessions, Start(), OnConnectionAccepted(), foreach() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, while(), RaiseDeviceFound(), Open.Nat.Discovery, Search(), Receive(), if() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Observable, OnCompleted(), foreach(), if(), OnError(), Perpetuum.Reactive (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, Perpetuum.RequestHandlers.Zone.Containers, while(), InRange(), CheckActiveModules(), if(), CheckFieldTerminalRange() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, Reset(), RemoveMissionInProgress(), IsMissionCurrentlyRunning(), Perpetuum.Services.MissionEngine.AdministratorObjects, NofRunningMissions(), MissionInProgressCollector (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, PlayerItemProgress, UpdateProgess(), SubmitItem(), UpdateOrDeleteItem(), Perpetuum.Zones.Intrusion, IsInRangeOf3D(), AppendTopScoresToPacket() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, if(), DiscoverDevicesAsync(), DiscoverAsync(), DiscoverDeviceAsync(), foreach(), Open.Nat (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickCategoryMain_Click(), PickCalibrationCategory_Click(), PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), PickCalibrationAttribute_Click(), NewItemDialog() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, OnAction(), if(), GeoScannerModule(), ConsumeAmmo(), MiningProbeAccuracy(), CalculateValue() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), SetLoots(), RemoveFromZone(), Perpetuum.Services.Relics, IsAlive(), PopRelic() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, SaveLayers(), GetPassablePositionFromDb(), CreateArea(), FixZ(), IsWalkableForNpc(), Perpetuum.Zones (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), Perpetuum, IsCategory(), IsUniqueCategoryFlags(), IsCategoryExists(), IsAny() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, if(), catch(), foreach(), DeleteMail(), WriteMailToTargets(), NewMassMailCount() (+5 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCell(), for(), foreach(), FloodFill(), while(), GetCells() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToOnlineCharacters(), SendToCharacter(), SendToCharacters(), SendToClient(), SendToAll(), SendByCorporationRole() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), Map(), return(), ReleaseAllUpnp(), Stop(), InitGame(), catch() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), ToDictionary(), Perpetuum.Containers, PublicCorporationHangarStorage() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, Perpetuum.Groups.Corporations, SetLogging(), ReloadItems(), return(), if(), AcceptVisitor() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, GetAsUnit(), DebugDictionary(), DeleteFromDb(), Equals(), ToString(), Perpetuum.Zones.PBS.Connections, return() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, SendTerrainData(), ResetLogoutTimer(), SendPacket(), SendBeamIfVisible(), SendBeam(), NullZoneSession (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, GetDebugInfo(), AcceptVisitor(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), ToDictionary(), IsContributing(), OnUpdate() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, IsHostilePlayer(), HasCommandBotPrimaryLock(), IsHostileFor(), IsDetected(), AcceptVisitor(), OnUpdate(), UpdateVisibility() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnDead(), CheckDefinitionRelatedConditionsOrThrow(), Initialize(), GetConstructionRadius(), catch(), PerpetuumException(), OnSummonSuccess() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, Perpetuum.AdminTool.EquipmentSets, SetIdExpr(), RawSqlChange(), BuildUpsertThreshold(), BuildInsertMember(), BuildDeleteMember() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, HandleRequest(), ChangeAmmo(), using(), if(), CheckActiveModules() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomDummyDecoyOthers(), FilterByMissionLevel(), GetRandomByMissionLevelAndRaceID(), FilterByRaceID(), Perpetuum.Items.Templates, GetRelatedTemplateOrDefault() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetMaterialMultiplier(), GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), return(), RealMaxSlotsPerCharacter() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionIssuer(), FromRecord(), CheckStanding(), MissionStandingChange(), ToString(), ToDictionary() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, AddToDictionary(), IsRelated(), foreach(), AppendToPacket(), ItemProperty(), UpdateIfRelated(), ToDictionary() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Point(), Factory(), Perpetuum.Zones.Terrains.Terraforming, FeedbackTypeSelector, VisitSingleTileTerraformingOperation(), using(), VisitBlurTerraformingOperation() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, ValidateSelectedPoints(), LoadAllValidators(), TwoPointIslandValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TargetSelectionValidator(), if() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, HandleRequest(), RelocateItems, if(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ToDictionary(), ProductionInProgressRepository(), PauseProduction(), ResumeProduction(), switch(), ProductionInProgress(), GetAllByFacility() (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindSpawnPosition(), CompareTo(), CalculateCost(), FindNextRoamingPosition(), Distance(), ToString(), GetHashCode() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): Presence.cs, LoadFlocks(), ClearFlocks(), FlockFactory(), CreateFlock(), AddDebugInfoToDictionary(), OnFlockNpcCreated(), ToDictionary() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, catch(), AddItemInfo(), Build(), AddEntityInfo(), Perpetuum.RequestHandlers, if() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, IsValidSpawnPosition(), FindSpawnPosition(), IsLocalRadiusClearForBase(), CheckTimer(), foreach(), Update(), RunTask() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): Damage.cs, DamageBuilder, CalculateDamages(), Build(), CalculatePlantDamages(), Damage(), Perpetuum.Modules.Weapons, WithDamages() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), Perpetuum.Network, Send(), SendAsync(), SendHandshake(), OnReceived() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, while(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch(), SendBitmapFinished(), FromRecord(), DrawEllipseOnPoint() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithBulletTime(), IBeamBuilder, Beam(), Perpetuum.Zones.Beams, Build(), WithVisibility(), WithState() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetExtensionsByAggregateField(), GetExtensionPrerequireTree(), GetPrerequiredExtensionsOf(), GetRequiredExtensions(), GetExtensionIDsByName(), GetExtensionByName() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, JoinMember(), GetGangByMember(), Perpetuum.Groups.Gangs, IGangManager, RemoveMember(), DisbandGang() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, Touch(), ReleaseAll(), RegisterMapping(), ReleaseSessionMappings(), Open.Nat, GetSpecificMappingAsync(), GetAllMappingsAsync() (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, InsurancePriceRefreshService, if(), catch(), Update(), Refresh(), Stop() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, UnequipAmmo, HandleRequest(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, if(), CheckContainerType() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, foreach(), GetUnitsWithinRange2D(), GetVisibility(), GetVisibleUnits(), IsInRangeOf3D(), IsVisible(), Perpetuum.Units (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, HealWallsInRadius(), GetWallHealerCycleTime(), CreateDeployableItem(), GetWallHealerRadius(), IsMedicineLeft(), OnEnterZone(), OnUpdate() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail, OpenMail(), SendWelcomeMailBeginTutorial(), NewMailCount(), ListUsedFolders(), DeleteMail() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, UnstackAmount, if(), HandleRequest(), using(), Perpetuum.RequestHandlers (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Update(), Pop(), Perpetuum.StateMachines, StackFSM, Push(), OnStateChanged() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, Unit, return(), Perpetuum.Units, ToString(), SetFlag(), if() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, ToVector2(), Perpetuum, OffsetInDirection(), return(), IsInRange(), GetNearestPoint(), DirectionTo() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetValue(), DataRecordStepper(), default(), GetStepper(), Contains(), valueFactory(), RecordsToDictionary() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetParentModule(), AcceptVisitor(), Ammo, GetOrLoadParentEntity(), ModifyOptimalRange(), ModifyFalloff() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, OnUpdate(), Use(), Update(), IsInAlarmSwitchRange(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), CanUseAndCheckError() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), MineralConfigurationReader, return(), ReadAll(), Perpetuum.Zones.Terrains.Materials.Minerals, foreach() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, Init(), AddToDictionary(), if(), DockingBaseMapVisibility(), SetDockingBaseVisibleOnMap(), PBSTerritorialVisibilityHelper() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, EconomySnapshotService, if(), Perpetuum.Services.Economy, catch(), Init(), TakeSnapshot() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, Deserialize(), IServerInfoManager, if(), GetServerInfo(), ServerInfo, PostCurrentServerInfoToWebService() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadTop10CorpAsync(), Perpetuum.AdminTool.Economy, while(), LoadTotalNicAsync(), LoadIdleNicAsync(), LoadAllBalancesAsync() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, ToString(), NotImplementedException(), SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, if(), GetAllActivePresences() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), if(), GetMostValuableTarget(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueManager, foreach() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetProximityProbeEids(), values(), Perpetuum.Groups.Corporations, return(), GetMaximumProbeAmount(), Create() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), OnUnitsFound(), SendDeviceDead(), ReloadRegistration(), SendDeviceCreated(), IsAllProbesVisible(), GetMaxRegisteredCount() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, GetByName(), IEntityDefaultReader, GetByEid(), GetDefinitionsByCategoryFlag(), Perpetuum.EntityFramework, GetAll() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, IsAnyConstructibleWithinRadius2D(), IsOverlappingWithCategory(), IsUnitWithCategoryInRange(), Perpetuum.Zones, GetUnitsWithinRange2D(), GetBuildingsDictionaryForCharacter(), GetStaticUnits() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), OnApplyingEffect(), SetRenewRequired(), RemoveEffect(), CanApplyEffect() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, ICustomRiftConfigReader, GetDestinations(), GetExclusionCategories(), GetPosition(), GetDestination(), TrySpawnRift(), IsExcluded() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, FromRecord(), CollectMyMissions(), foreach(), ToDictionary(), MissionAgent(), if() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, RemovePlayer(), ProcessQueue(), ProcessQueueAsync(), QueueItem, Perpetuum.Zones, foreach(), EnqueuePlayer() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), OnSaveClick(), OnRemoveClick(), Perpetuum.AdminTool.Views, OnShowFlocksClick(), OnAddClick() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, IZoneSession, CancelLogout(), EnqueueLayerUpdates(), SendTerrainData(), SendBeamIfVisible(), SendBeam() (+4 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Delete(), Perpetuum.Groups.Gangs, GetAll(), DeleteMember(), Get(), GetGangIDByMember(), Insert() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, IsInRange(), ModifyValueByOptimalRange(), SendModuleErrorToPlayer(), SendModuleStateToPlayer(), if(), ActiveModule(), AddProperty() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), GetZoneConfig(), GetZoneRelicConfiguration(), RelicZoneConfigReader(), Perpetuum.Services.Relics, RelicZoneConfig() (+3 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.18
Nodes (11): SAP.cs, using(), SendSAPPlayerInfoPacketToPlayer(), OnTakeOver(), BroadcastSAPInfoPacket(), ExtendTimerOnce(), if(), OnRemove() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), Perpetuum.Services.Relics, GetNextRelicType(), if(), OutpostRelicManager(), MakeRelic() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, TierInfo(), ToDictionary(), ToString(), return(), if(), Equals() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), IntrusionHelper, DoSiegeCorporationSharePayOut(), DoSiegeCorporationSharePayOutAsync(), GetMySitesLog(), catch() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, When(), WhenNonQuery(), RowsAffectedFor(), Record(), foreach(), Perpetuum.Tests.Fakes.Data (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): Egg.cs, BeginSummonState(), AddSummoner(), WaitForSummonersState(), if(), Summoner(), foreach(), OnSummonSuccess() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Update(), return(), PerpetuumException(), GetAll(), Perpetuum.Accounting, Insert(), GetBySteamId() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), ToDictionary(), Perpetuum.Log, CorporationTechTreeLogger() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, GetStrategy(), CombatTargetSelectionStrategy(), TargetRandom(), primaryLockSelectionStrategy(), TargetClosest(), TargetPropagatedPrimary(), TargetMostHatedOrClosest() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), GetGenerators(), LootGenerator(), if(), Generate() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, for(), BuildUpnpNatDeviceInfo(), CreateUdpClients(), switch(), Open.Nat.Upnp, lock(), ReadXmlResponse() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ContainerScanner(), BuildScanResultPacket(), Visit(), ScanItems(), foreach(), if() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), OnSubscribe(), foreach(), Perpetuum.Zones.Beams, if(), BeamService() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetReputationFor(), SetStanding(), GetStandingsList(), ReloadStandingForCharacter(), Perpetuum.Services.Standing, IStandingHandler (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, OptionalPropertyCollection, OnPropertyChanged(), Get(), GetEnumerator(), if() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadNicOutLast30Async(), LoadAsync(), LoadActivePlayerCountAsync(), LoadInsuranceCoverageAsync(), if(), while() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, Perpetuum.Services.ExtensionService, SelectById(), TryGet(), GetLevel(), foreach(), CharacterExtensionCollection() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, if(), Extension(), Equals(), GetHashCode(), FromDbDataRecord(), ToDictionary() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): Module.cs, Perpetuum.Modules, GetPropertyModifier(), ParentIsPlayer(), GetPropertyModifiers(), BuildModuleInfoPacket(), Unequip(), UpdateProperty() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, Perpetuum.AdminTool.Editing, if(), RawSqlChange(), foreach(), ComputeChanges(), BuildInsertEntityWithStats() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, IsDetected(), HunterDrone(), GetVisibleUnits(), if(), UpdateUnitVisibility(), Perpetuum.Zones.RemoteControl (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, StartServer(), StopServer(), while(), ServerStart(), if(), PerpetuumServerService2() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, Perpetuum.AdminTool.Packages, BuildUpdatePackage(), BuildInsertPackageWithItems(), foreach(), BuildInsertPackageItem(), BuildInsertPackage() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, if(), HasDuplicateIngredients(), LoadFromClone(), Initialize(), AddComponent() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Stop(), foreach(), Perpetuum.Threading.Process, Start(), CompositeProcess(), _updater() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, ConvertInt(), ConvertEnumerableStringObject(), converter(), ConvertFloat(), switch(), if(), foreach() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), OnRemovedFromZone(), OnEnterZone(), if(), ToDictionary() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, Update(), while(), CalculateHashCode(), Perpetuum.Data, foreach(), if() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, ToDictionary(), OnUpdate(), Perpetuum.Zones.PBS.ArmorRepairers, OnEnterZone(), PostCoreSubtract(), GetDebugInfo(), GetChargeAmount() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigReader(), ZoneRiftConfigRepository(), ZoneRiftConfig(), GetZoneConfig(), CreateZoneRiftConfigFromRecord(), GetMaxRifts() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, FlocksView(), while(), Perpetuum.AdminTool.Views, OnAddClick(), OnSaveClick(), OnReloadClick() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ToDictionary(), ProgressCounter(), ToString(), OnHandleMissionEvent(), foreach(), DropLootFromSecondaryDefinitionToZone() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToString(), IsNeighbouring(), Perpetuum.Collections.Spatial, ToArea(), GetNeighbours(), while(), ComputeDistrict() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetDockingBase(), CheckFacilitySlots(), CreateSystemStorage(), foreach(), OnRemoveFromGame(), if(), GetStorage() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, CompareTo(), FindNextRoamingPosition(), TryGetMaxHomeRange(), GetHashCode(), ToString(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, foreach() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), Perpetuum.Zones.NpcSystem.ThreatManaging, if(), ThreatManager, Remove(), foreach() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ArgumentOutOfRangeException(), Add(), AppendToPacket(), AddToDictionary(), Perpetuum.Items, ToString(), ResetToDefaultValue() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.18
Nodes (11): Presence.cs, OnUpdate(), Presence(), OnFlockRemoved(), Log(), CreateAndAddFlocks(), CreateAndAddFlock(), foreach() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), ChannelLoggerFactory(), ChannelLogger(), MemberLeft(), Log(), IChannelLogger (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, OnUpdate(), AddThreat(), OnBeforeRemovedFromZone(), RemoveFromZone(), SetCommandRobot(), Scoop(), SetBandwidthUsage() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Tile, ToDictionary(), ToPosition(), Position(), FromDictionary(), ListEnvironmentDescriptions(), Perpetuum.Zones.Environments (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Remove(), if(), foreach(), OnEffectChanged(), EffectHandler(), while(), Update() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemScoreSum(), BuildComponents(), CreateFromDictionary(), RobotTemplateFactory(), OnValidate(), OnBuild(), Perpetuum.Items.Templates (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, CombatLogger(), catch(), Save(), Factory(), if(), Log() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, if(), AsyncProcess(), AsTimed(), CompositeProcess(), ToAsync(), while() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, BoundingArea(), Start(), HighwaySegmentInfo, IsPointWithinRange(), Perpetuum.Zones.PBS, GetLiveHighwaySegments(), using() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, while(), StoredProcedureConformanceTests, RoutineNames(), ProcedureNameFromDocumentedFileName(), Every_documented_function_exists(), Perpetuum.Tests.Integration.Schema (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CanTransfer(), AddMember(), CancelAllCorporationOrders(), CanPayOut(), LogTransaction(), return(), PrivateCorporation() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, SetRole(), HasRole(), IsAnyRole(), Perpetuum.Groups.Corporations, HasAllRoles(), GetRelatedRemoveAccess(), CleanUpHangarAccess() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, BlobHandler(), BlobEffectProperty(), ApplyBlobPenalty(), UpdateBlobLevel(), Perpetuum.Zones.Blobs, if() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, GetAll(), Delete(), DeleteNeutralStandings(), IStandingRepository, Perpetuum.Services.Standing, InsertOrUpdate() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpSearcher(), if(), PmpNatDevice(), Open.Nat.Pmp, IsSearchAddress(), Discover() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ShouldStopFleeing(), Enter(), Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), ComputeRetreatDistance(), Update(), WriteLog() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), Stop(), RemoveFirstProcess(), if(), Perpetuum.Threading.Process, IProcessManager (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnError(), SetupEffect(), Perpetuum.Modules, if(), AddProperty(), AcceptVisitor() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, FromRecord(), ContainerLocator, DeleteFromDb(), GetIssuerCorporationByCategory(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, switch() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, OnPickCategoryClick(), InitializeComponent(), OnDiscardClick(), OnDeleteEntityClick(), OnAddStatClick(), Perpetuum.AdminTool.Views, while() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), OnSaveClick(), Perpetuum.AdminTool.Views, OnTestClick(), OnCancelClick(), if() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, while(), return(), foreach(), PerpetuumException(), Perpetuum.Zones.PlantTools, GetTargetPlantType(), catch() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, GetHarvestedAmountPerCycle(), Factory(), HarvestPlant(), if(), return() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, if(), WriteReportByType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch(), DrawWorstSpotsMap(), DrawEllipseOnPoint() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), UpdateIndustrialTarget(), WriteLog(), if(), ReturnToHomePosition() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Perpetuum.Services.Channels, Insert(), HasMembers(), IChannelMemberRepository, IsMember(), Get() (+3 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), GetFinishedAndLastMissions(), if(), GetSuccessfullyFinishedMissions(), FinishedMissionsClearCache(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetSlotExtensionBonus(), Perpetuum.Services.ProductionEngine.Facilities, GetTimeExtensionBonus(), GetFeeExtensionBonus(), InsuranceQuery(), GetInsuranceDays(), GetFacilityInfo() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), PaybackCollateral(), GetLocalPublicContainer(), PaybackHalfCollateral(), if(), PaybackReward(), WriteLog() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, GetVolunteer(), Perpetuum.Groups.Corporations, IVolunteerCEOService, TakeOverCeoRole(), SendVolunteerStatusToMembers(), ClearVolunteer() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Describe(), AttributeFlagsCatalog(), Bit(), IsSet(), if(), Perpetuum.AdminTool.Entities (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), ZoneCreateTerraformLimit, if(), HandleRequest(), foreach(), for() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, InitAmmo(), AddChild(), ConsumeAmmo(), CheckLoadableAmmo(), GetAmmo(), ClearChildren(), VisitAmmo() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnReloadClick(), InitializeComponent(), OnApplyCategoryClick(), EntitiesView(), OnNewEntityClick(), OnCategoryTreeSelectedItemChanged(), while() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Start(), ProcessQueue(), Stop(), StopAndDispose(), Perpetuum.Players, IsUpdateValid(), foreach() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), if(), IsPositionValidForPlantingOrThrow(), IsWallConditionsMatch(), IsWallAmountMatch(), for(), PutPlantOrThrow() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, IsActive(), CalculateDecalibrationPenalty(), CreateFromRecord(), if(), GetDecalibratedEfficiencies(), return(), SetRounds() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): Flock.cs, OnAllMembersDead(), LootGenerator(), CreateMemberInZone(), if(), Flock(), Log(), RemoveMember() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetupEffect(), SetCorporationEid(), GetTargets(), Perpetuum.Zones.Effects, OnRemoved(), if() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, GetRunningMissionsSql(), Init(), ToString(), SetCurrentTargetOrder(), LoadZoneTargets(), Perpetuum.Services.MissionEngine.Missions, CreateFromProgressUpdate() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, HandleRequest(), BackgroundProcess(), catch(), foreach(), using(), Perpetuum.RequestHandlers.Markets (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): Item.cs, AddPropertiesToDictionary(), CanStackTo(), GetBasePropertyModifier(), Unstack(), UpdateAllProperties(), foreach(), StackTo() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, CheckState(), ExpireWave(), FindSpawnPosition(), CheckReinforcements(), GetActiveReinforcments(), GetNextWave(), OnSpawning() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Perpetuum.Services.MarketEngine, ExtensionPointActivator(), Activate(), if(), CreditActivator(), Ice() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, ZoneTicket(), TryDecrypt(), using(), Perpetuum.Zones, if(), Encrypt() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, PBSActiveObjectAction(), OnInsertToDb(), ExtractWithinRange(), OnLoadFromDb(), GetDebugInfo(), OnUpdateToDb(), ToDictionary() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), in(), TeleportDescriptionRepository(), Perpetuum.Zones.Teleporting, Insert(), if() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, SetDeconstructionRight(), Perpetuum.Zones.PBS.DockingBases, OnUpdate(), OnEnterZone(), foreach(), Kill(), IsDeconstructAllowed() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonCharacterPoints, SeasonActivityRate, Season, Perpetuum.Services.Seasons, SeasonTier, SeasonPackageItem (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, Perpetuum.Modules.EffectModules, AddProperty(), CanApplyEffect(), OnApplyingEffect(), if(), OnError() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, if(), lock(), CheckTradersAndThrowIfFailed(), HandleRequest(), catch(), using() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, Perpetuum.Modules, UnitVisibility(), ModifyValueByReactorRadiation(), OnAction(), OnError(), GetDamageBuilder(), foreach() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Open(), Close(), ChangeDatabase(), CreateCommand(), Dispose(), FakeDbConnection() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, OnUpdate(), Perpetuum.Zones.RemoteControl, foreach(), IsHostileFor(), catch(), OnBeforeRemovedFromZone(), SetTurretType() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, switch(), if(), HandleRequest(), SocialConfirmPendingFriendRequest, PerpetuumException(), Perpetuum.RequestHandlers.Socials (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, foreach(), GetNeighbours(), if(), SqrDistance(), Position(), Point(), for() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Delete(), Get(), DeleteByID(), Perpetuum.Items.Templates, GetAll() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ScoringModeOption(), ObjectiveFilterOption(), IsCategoryMatch(), OnPropertyChanged(), foreach(), ActivityTypeOption(), catch() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, while(), UpdateRelics(), AddRelicToZone(), RefreshBeam(), foreach(), DoGetRelicListDictionary(), SpawnRelic() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, GetAll(), Get(), Delete(), Perpetuum, IReadOnlyRepository, Update() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), LoadFromClone(), HasDuplicateConfigColumns(), foreach(), Initialize(), AddConfigRow() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, if(), GetRobot(), GetOrLoadRobotForCharacter(), LoadRobot(), IsSelected(), Perpetuum.Robots (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems(), HandleRequest(), CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, AppendLong(), AppendByte(), AppendGuid(), AppendInt(), AppendByteArray(), BinaryStream(), for() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, UpdateRelatedProperties(), BuildPropertiesDictionary(), InitProperties(), CheckCpuForModule(), CamouflageUpdate(), CheckPowerGridForModule(), CamouflageBonus() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, using(), ExecuteSingleRow(), return(), SetParameters(), Timeout(), Perpetuum.Data, ExecuteNonQuery() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, EnqueueTerraformingOperation(), DequeueTerraformingOperations(), AffectedTile(), ProcessAffectedPositions(), SendAffectedPositions(), TerraformHandler(), while() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, while(), UnusedLanguages(), TryAddLanguage(), Perpetuum.AdminTool.Translations, TryAddKey(), Save(), RemoveRow() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems(), using(), Perpetuum.RequestHandlers, CheckContainerType() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, LoadAllAsync(), if(), while(), Perpetuum.AdminTool.Templates, ToIntArray(), ToLong() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, foreach(), if(), Perpetuum.Log.Loggers, while(), Flush(), FileLogger() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToDictionary(), CreateFromDataRecord(), Perpetuum.Services.TechTree, GetEnablerExtension(), GetHashCode(), Extension(), Traverse() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, foreach(), ResetDynamicDespawnTimer(), OnSpawned(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnUpdate(), OnFlockAllMembersDead() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, IZone, GetUnit(), RemoveUnit(), SetGang(), Perpetuum.Zones, Enter() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, EntityDefaultRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), CreateTransactionAsync(), Query(), CreateTransaction(), TransactionScope(), Perpetuum.Data (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, BlockingInfo(), ZoneExtensions, DrawBlockingByDefinition(), Perpetuum.Zones, DrawEnvironmentByUnit(), DrawEnvironmentForDecor(), DrawEnvironmentByDefinitionAndPosition() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnReloadClick(), Perpetuum.AdminTool.Views, OnAddThresholdClick(), EquipmentSetsView(), if(), InitializeComponent() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, foreach(), ZoneSectorList(), LoadAll(), ZoneSector, Perpetuum.RequestHandlers, if() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName, HandleRequest(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, QuadTreeNode(), TryAdd(), Perpetuum.Collections.Spatial, Remove(), GetNodes(), GetItems() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), ArtifactRepository(), GetArtifactInfo(), DeleteArtifactsByMissionGuid(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), GetSpecificMappingAsync(), PmpNatDevice(), RegisterMapping(), Open.Nat.Pmp, ToString(), GetAllMappingsAsync() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Crypt(), Decrypt(), lock(), Perpetuum, Rc4InitializeByte() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Stop(), Log(), OnMessageReceived(), Start(), foreach(), Perpetuum.Services.EventServices, AttachListener() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), GetDefaultValue(), GetFormula(), if(), Perpetuum, IsPublic() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnCompletedTransaction(), BaseInfoToDictionary(), Entity(), foreach(), if(), OnSaveToDb(), OnPropertyChanged() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, ActiveCoreState(), PBSTurret(), IsHostile(), Enter(), IsHostileCorporation(), OnUpdate(), if() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToString(), ZoneConfigurationReader(), Perpetuum.Zones, GetAll(), IZoneConfigurationReader, GetStorage() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Load(), foreach(), if(), WeatherService(), WeatherEventListener(), StrongholdPlayerStateManager() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, CharacterFittingPresetRepository(), Sender(), HandleRequest(), if(), Perpetuum.RequestHandlers.FittingPreset, GetFittingPresetRepository() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, UserZoneUnitRepository(), if(), Delete(), GetAll() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), if(), AddProperty(), SetupEffect(), Perpetuum.Modules.EffectModules, ShieldGeneratorModule() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, CharacterWalletHelper(), AddToWallet(), SubtractFromWallet(), walletFactory(), TransferCredit(), if() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, catch(), TcpConnection(), OnHandleSocketException(), OnProcessReceivedRawData(), Receive(), if(), OnReceived() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, Build(), if(), Factory(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, foreach(), Visit(), Perpetuum.Zones.Scanning.Scanners, GetRandomModifier(), if(), CalculateTime() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, ForceDeconstruct(), SetToDeconstruct(), OnOrphanedStateChanged(), SetOnlineStatus(), SendNodeUpdate(), OnOnlineStatusChanged(), SendAttackAlert() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetCommon(), Update(), Insert(), GetAllByCharacter(), Get(), GetAll() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Dispose(), if(), NewBuilder(), Start(), Perpetuum.Zones.Beams, BeamExpiredCallback() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, while(), UpdatePrimaryTarget(), CombatAI(), if(), SetLockForHostile(), ProcessHostiles(), BuildPath() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), AddAggModRow(), foreach(), Initialize(), AddModPropertyRow(), RemoveModPropertyRow() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), Read(), Perpetuum.Threading, TimeoutException(), if(), ReadLock() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetWinnerPlantTypeBasedOnFertility(), foreach(), GetPlantInfoForClient(), GetSpreadingBasedWinnerPlantType(), for(), GetPlantRule() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, OnLogoutClick(), OnCommitClick(), Perpetuum.AdminTool.Views, MainWindow(), OnOpenSettingsClick(), Close() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, PickClosestTerminalForProduction(), PickClosestMissionLocation(), if(), foreach(), GenerateFakeInfoForArtifact(), GenerateFakeInfoWithSearchOriginAndRandom(), GenerateFakeInfoForFetch() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, if(), foreach(), CleanUp(), catch(), Update(), using() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AcceptVisitor(), Perpetuum.Zones.Eggs, if(), OnSummonSuccess(), IsHostileFor(), Initialize() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, LoadFromClone(), RemoveRow(), Perpetuum.AdminTool.NewRobot, HasDuplicates(), foreach(), ExtensionPickItem() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): Layer.cs, fixed(), CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains, SetArea(), SetValue(), if() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, Perpetuum.AdminTool.Templates, ApplySnapshot(), OnIsQueuedChanged(), OnPropertyChanged(), CreateNew(), RobotTemplateSnapshot (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Profiler, return(), Perpetuum, ExecutionTimeOf(), CreateUpdateProfiler(), action() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, AddBonus(), ActiveBonuses(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionBonusObjects, MissionBonusCollector, RemoveBonus() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetItemReserchLevelByCalibrationProgram(), GetOriginalDefinitionFromPrototype(), GetProductionDuration(), Perpetuum.Services.ProductionEngine, GetResultingDefinitionFromCalibrationDefinition(), GetPrototypePair(), IsPrototypeDefinition() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), if(), GetBalance(), AccountWallet(), Perpetuum.Accounting, SetBalance() (+2 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, HandleRequest(), catch(), foreach(), if(), PBSMakeConnection, using() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), NonPersistentArtifactInfo(), if(), DynamicArtifactInfo(), GenerateArtifactInfo(), ArtifactInfo() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), Factory(), AddMember(), ReprocessSession(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, Use(), Perpetuum.Services.MissionEngine.MissionStructures, CreateSuccessBeam(), CanUseAndCheckError(), AcceptVisitor() (+1 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, catch(), AutoMarketViewModel(), CanRefreshNow(), Perpetuum.AdminTool.ViewModels, OnIsRefreshingChanged(), LoadAsync() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), ProductionLiveComponent, ToDictionary(), Perpetuum.Services.ProductionEngine, EffectiveAmount(), IsSkipped() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), if(), foreach(), ContainerFinder() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, CreateEffect(), UpdateAllProperties(), OnAction(), Perpetuum.Modules.EffectModules, if(), EccmModule() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetAllSparkExtensions(), GetAllMajorExtensions(), GetAllSchoolExtensions(), GetRobotComponentExtensionBonus(), GetExtensions(), foreach() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), RawSqlChange(), if() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, AddRow(), Initialize(), HasDuplicateFields(), foreach(), LoadFromClone(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, MarketAutoOrdersManager, ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine, Start(), Update(), RecalculatePricesAndRenewOrdersAsync() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, Perpetuum.AdminTool.Seasons, OnUnitScaleChanged(), OnPointsPerUnitChanged(), GetEffectiveRateLabel(), OnActivityTypeChanged(), if() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, GetAll(), ChannelRepository(), Delete(), Channel(), Perpetuum.Services.Channels, Update() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), if(), CreateWithRandomEID(), AcceptVisitor(), GetOrThrow(), PublicContainer (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Perpetuum.EntityFramework, EntityDynamicProperties, Contains(), Clear(), ToGenxyString(), return(), Set() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, LoadIssuer(), foreach(), AcceptVisitor(), CheckConsistency(), CoinQuantity() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, UnicastAddresses(), IPAddresses(), ipExtractor(), IPAddressesProvider, GatewayAddresses(), Open.Nat.Utils (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), Factory(), Perpetuum.Zones.CombatLogs, switch(), HandleCombatEvent(), ToDictionary() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SendStandingDataChangedToHosts(), GetOrAddStandingHolder(), foreach(), OnStandingUpdated(), if(), StandingHandler(), StandingsHolder() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, WriteLog(), Perpetuum.Services.TechTree, GetAll(), GetLogEventRecords(), values(), if() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), foreach(), RefreshAsync(), catch(), CanRefresh() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, TransportAssignment(), using(), PrepareDeliverOneAssignment(), SendCommandWithTransportAssignmentsAndContainer(), if(), foreach(), catch() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Seasons, if(), RefreshOriginalFromCurrent() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, if(), foreach(), BuildScanOneTileResultPacket(), Visit(), using(), OnMineralScanned() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, ChatEcho(), DirectMessenger(), if(), NpcChatEcho(), HandleMessage() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker(), CheckExtensions(), Check(), if(), CheckItemEnablerExtensions(), Visit() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, Perpetuum.Zones.Effects, NewToken(), if(), ToString(), EffectToken(), GetHashCode() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, IHaveStandingLimit, if(), AddStandingInfoToDictonary(), Perpetuum.Zones.PBS, PBSStandingController(), IStandingController (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), SaveBitmap(), if(), CreatePassableBitmap(), CreateBitmap(), Bitmap() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiers(), EffectHelper(), foreach(), GetEffectDefaultModifiersDictionary(), GetEffectInfo(), GetEffectInfosDictionary() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, GetDebugInfo(), AcceptVisitor(), Perpetuum.Zones.PBS.CoreTransmitters, PBSCoreTransmitter(), ToDictionary(), if() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, ToDictionary(), ToString(), Perpetuum.GenXY, FromObject(), FromDictionary(), GetHashCode(), IsEmpty() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), IsActivePresence(), SetActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, ReferenceEquals(), SapAttackerPresence() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetCorporationApplications(), DeleteAll(), foreach(), GetApplications(), GetApplicationsByCharacter(), ToDictionary() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), EntityDetailViewModel(), RemoveSelectedStat(), Perpetuum.AdminTool.ViewModels, EnqueueDelete(), OnRowChanged(), AddStat() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, IGangRepository, InsertMember(), Perpetuum.Groups.Gangs, DeleteMember(), UpdateLeader(), GetGangIDByMember() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, return(), Perpetuum.Bootstrapper.Modules, LoggersModule, LoggerCache(), Load(), if() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, foreach(), CheckDeploymentAndThrow(), ApplyEffect(), OnEnterZone(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSReprocessEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSRepairEnablerNode (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), return(), Create(), if() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), Perpetuum.Zones.Terrains, SetTerrafomProtectionCircle(), CreateGarden(), action(), ClearConcreteCircle(), ClearPlantsCircle() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, AddTrade(), if(), Perpetuum.Services.Trading, lock(), TradeService, ClearTrade() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), SetValue(), OnPropertyChanged(), OnAfterPropertyChanging(), NullProperty(), if(), OnPropertyChanging() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), Redeem(), RedeemDone(), if(), foreach(), for(), CreateFromRecord() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, AcceptVisitor(), if(), Prepare(), ProcessAreaHelper(), return(), FillBufferWithCurrentAltitude(), DoTerraform() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, CpuProperty(), AddProperty(), CalculateValue(), if(), SimulateFitting(), PowerGridProperty(), DecayChanceProperty() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), Write(), NpcDeathLogEvent, if(), GetHistory(), Perpetuum.Players (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), Enter(), PBSHighwayNode(), RefreshAll(), foreach(), if(), EnergyStateFactory() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, SetFlags(), return(), HasFlags(), ClearAllConcrete(), Equals() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, foreach(), EnsureLock(), BuildPath(), SupportAI(), UpdateMovement(), while(), if() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, switch(), Perpetuum.Accounting.Characters, CharacterWallet(), GetBalance(), OnCommited(), OnBalanceUpdating() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Perpetuum.Services.Channels, ChannelBanRepository, GetBannedCharacters(), IsBanned(), Ban(), UnBan() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): LandMine.cs, LandMine, IsInRangeOf3D(), GetNoticedUnits(), AcceptVisitor(), OnUpdate(), OnUnitsFound(), UpdateUnitVisibility() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), if(), BuildInsert(), BuildDelete(), ComputeBulkChanges(), foreach() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, Perpetuum.RequestHandlers.Sparks, CheckExtensionLevelAndThrowIfFailed(), if(), HandleRequest(), SparkTeleportUse(), using() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, MissionStructure(), CreateSuccessBeam(), AcceptVisitor(), IsBeamPublic(), CreateInteractionBeam(), if() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, OnShowPackagesChanged(), Perpetuum.AdminTool.ViewModels, SeasonsViewModel(), ShowSeasons(), if(), foreach(), BackToList() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, GetTargetContainer(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers, CreateItem() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), IsMatchingWithItem(), GetCalibrationDefaults(), GetResearchLevelByDefinition(), if(), GetResearchLevel() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), Perpetuum.Zones.Terrains.Materials, foreach(), GenerateRareMaterials(), CreateFromDbDataRecord(), if() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), ComputeBulkChanges(), foreach(), RawSqlChange(), BuildInsert(), Perpetuum.AdminTool.Editing (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), Perpetuum, ReverseTensionedEaseInEaseOut(), Vector2(), DistanceFalloff(), DirectionToVector(), DirectionTo() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, UpdateMovement(), while(), CoveringAI(), foreach(), PruneInactiveHostiles(), if(), BuildPath() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, ZoneSmooth, if(), return(), foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), foreach(), BuildPacket(), if(), Perpetuum.Zones.Scanning.Scanners, RandomizeDirection() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, GetRelicLoots(), IRelicLoot, RelicLootReader, Perpetuum.Services.Relics, HasValidLoots(), foreach(), CreateRelicLootFromRecord() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Start(), IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Perpetuum.Services.Relics, Update() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, catch(), EnqueueAccount(), foreach(), Start(), Update(), Stop(), Perpetuum.Services.Relay (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), AutoMarketConfigViewModel(), catch(), LoadAsync(), if(), foreach() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), using(), GetTeleport(), GetTeleportDescription(), CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, Ban(), IsBanned(), Perpetuum.Services.Channels, UnBanAll(), IChannelBanRepository, UnBan() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): Mission.cs, GenerateMissionFromRecord(), ArgumentOutOfRangeException(), switch(), if(), InitIssuer(), Mission(), LoadIssuer() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategoryAndLevel(), IsRandomMissionAvailable(), Perpetuum.Services.MissionEngine, IsCollectorAvailable(), IsConfigMissionAvailable(), CheckTutorialMissions(), GetConfigMissionsByCategoryAndLevel() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, Perpetuum, Create(), foreach(), if(), ToString(), SetData() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnLoaded(), SeasonsView(), RequestBack() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, GetFlockOrThrow(), Perpetuum.Zones.NpcSystem.Flocks, SpawnAllMembers(), MembersCount(), GetMembers(), foreach() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Reset(), if(), IntervalTimer(), Perpetuum.Timers, action(), IsPassed() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, Perpetuum.RequestHandlers.Markets, switch(), using(), if(), foreach(), HandleRequest() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, CreatePortMapListen(), CreatePortMapAsync(), MappingException(), if(), while(), NotSupportedException(), InternalCreatePortMapAsync() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), Update(), AsyncProcess(), catch(), if(), Perpetuum.Threading.Process (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCharacters(), SetCommand(), if(), SetupMessageSender(), MessageBuilder(), SetData() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetAllDefaultCorporationEid(), GetIndustrialCorpByAlliance(), SelectOpposingAlliance(), if(), LoadAllianceInfo(), IsCorporationDefault(), GetAllianceEidByPostFix() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Perpetuum.Zones.Intrusion, ToDictionary(), SaveToDb(), SetOwner(), if(), IntrusionSiteInfo() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): Gate.cs, Gate(), HasAccess(), for(), DeleteAndCleanUp(), using(), UseGateWithCharacter(), if() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), NotImplementedException(), Perpetuum.Accounting.Characters, GetAllByAccount(), GetAll(), Get() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.22
Nodes (9): Creature.cs, OnUnitLockStateChanged(), OnUnitEffectChanged(), switch(), Perpetuum.Zones.NpcSystem, UpdateUnitVisibility(), UpdatePlayerVisibility(), SelectOptimalLockTargetFor() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, SaveParticipantsToDb(), if(), foreach(), CombatLogSaver() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, Authenticator(), AuthenticateAsync(), if(), Perpetuum.AdminTool.Data, ToSha1(), catch() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, RemoteArmorRepairModule(), OnRepair(), Perpetuum.Modules, AcceptVisitor(), if(), OnAction() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToDictionary(), ModuleInfo(), Perpetuum.Robots.Fitting, CreateFrom(), FittingPreset(), if() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, foreach(), GetRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter(), ClearMembersFromSql(), DeleteRegisteredMembers() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, RobotTemplateRelations(), GetAll(), foreach(), Perpetuum.Items.Templates, Get(), Init() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, IsInOperationRange(), foreach(), CreateItemShopEntryFromRecord(), GetEntry(), Buy(), EntriesToDictionary(), Perpetuum.Services.ItemShop (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnOkClick(), OnDoubleClick(), if(), InitializeComponent() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, SpawnNpcs(), Scan(), if(), CreateLoots(), ArtifactScanner() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, Load(), switch(), Perpetuum.Bootstrapper.Modules, foreach(), if() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), CheckDeploymentAndThrow(), ApplyEffect(), OnEnterZone(), SetDespawnTime(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), ToString(), SetActivePresence(), IsActivePresence(), DeactivatePresence(), Perpetuum.Zones.NpcSystem.Reinforcements (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), BuildInsert(), foreach(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneRemoteRepairAmount(), Perpetuum.Items.Ammos, ModifyDroneMiningAmount(), Initialize(), AcceptVisitor(), ModifyDroneArmorMax(), ModifyDroneDamage() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, TransactionLogEventBuilder, SetTransactionType(), SetCharacter(), SetInvolvedCharacter(), SetCreditChange(), Perpetuum.Common.Loggers.Transaction, SetCreditBalance() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, foreach(), RefreshAllAsync(), while(), RefreshTemplatesAsync(), RefreshEntitiesAsync(), Perpetuum.AdminTool.Common (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, GetTimeRemained(), EndEvent(), GetBonus(), Start(), Update(), SetEvent(), Stop() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): Lock.cs, Start(), Cancel(), Perpetuum.Zones.Locking.Locks, LockEventHandler(), AcceptVisitor(), Lock(), Update() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, HandleRequest(), foreach(), catch(), using(), Perpetuum.RequestHandlers.Zone, ZonePBSFixOrphaned (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, RemovePlayer(), LoadPlayerAndSendReply(), Perpetuum.Zones, SendReplyCommand(), IZoneEnterQueueService, GetQueueInfoDictionary() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Update(), ToHunterRetreatAI(), ToHunterApproachAI(), if(), Enter(), HunterPatrolAI() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, AuraEffect, foreach(), OnRemoved(), GetTargets(), EffectTargetSelector(), ToString(), Perpetuum.Zones.Effects (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, foreach(), AppendEntityInsert(), Build(), if(), RawSqlChange(), FormatConfigValue() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, GetDamageBuilder(), switch(), UpdateProperty(), CheckAccuracy(), Perpetuum.Modules.Weapons, ApplyEffectModifiers(), AcceptVisitor() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, GenerateNewNode(), foreach(), AddNode(), if(), WriteLog(), RunAction(), TryGetNode() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnNext(), IEventProcessor, OnError(), OnCompleted(), NotImplementedException(), HandleMessage() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), Perpetuum.Services.Social, ICharacterSocial, SetFriendSocialState(), GetFriendSocialState(), RemoveFriend() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), ToAggressorAI(), Enter(), if(), Perpetuum.Zones.NpcSystem.AI, IdleAI() (+1 more)

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Perpetuum.Timers, Reset(), ToString(), TimeTracker(), Update(), Extend()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), UnitProperty(), if(), foreach(), Perpetuum.Units, CalculateValue()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, ArgumentException(), Perpetuum.Tests.Fakes.Data, FromRows(), if(), Empty(), foreach()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Perpetuum.Containers.SystemContainers, return(), Trashcan, IsItemTrashed(), MoveToTrash(), Get()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, PerpetuumException(), using(), if(), HandleRequest(), GangLeave()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Receive(), Perpetuum.Network, Send(), TcpConnectionEventHandler(), Disconnect()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, foreach(), FindArtifactPosition(), HasArtifacts(), GetNextArtifactType(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, while()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, ConvertBack(), CategoryFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common, Convert(), AttributeFlagsDescriptionConverter

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties, IsRelated(), CalculateValue(), if()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, GateSetName, HandleRequest()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, GetAll(), if(), Perpetuum.Zones.NpcSystem.Presences, Get(), PresenceConfigurationReader, CreatePresenceConfigurationFromRecord()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Start(), Update(), RandomMovement(), Perpetuum.Zones.Movements, SelectRandomDirection(), if()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), Perpetuum.Zones.Locking, VisitUnitLock(), LockVisitor, VisitLock(), ILockVisitor

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, CreateFromRecord(), CreateOreNPCSpawn(), NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateNpcBossAddSpawn()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, StackItems, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, CheckTargetConsistency(), ResetMyDictionary(), PerpetuumException(), switch(), SetTargetPosition_ConfigTarget(), if(), Log()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, RampSample, PerpetuumException(), using(), Perpetuum.RequestHandlers.Zone, ZoneDrawRamp, MixValues(), HandleRequest()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), EffectBuilder(), Build(), WithPropertyModifier(), WithOwner(), WithDuration(), if()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, ProduceDirection(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, foreach(), BlurTerraformingOperation(), AcceptVisitor()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, GetProductionCostByED(), ProductionCostReader(), GetProductionCostModByED(), Perpetuum.Services.ProductionEngine, ProductionCost, IProductionCostReader

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), foreach(), RefreshAsync(), CanRefresh(), AutoMarketRawMaterialsViewModel(), catch()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), catch(), foreach(), DisplayException(), Perpetuum.Server, if()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): Turret.cs, AcceptVisitor(), OnUnitEffectChanged(), OnUnitTileChanged(), Perpetuum.Zones.NpcSystem, OnEnterZone(), OnUpdate(), AddLock()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, if(), MatchesFilter(), OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, foreach(), AddAutoMarketItemViewModel()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, ActiveHackingSAP(), IncrementPlayerScore(), OnModuleUse(), Perpetuum.Zones.Intrusion, AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), ToDictionary(), RemoveFriend(), Perpetuum.Services.Social, GetFriends(), foreach(), GetFriendSocialState()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), using(), TechTreeDonate(), foreach()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, if(), MissionHandler(), SignalParticipationAsync(), EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfo()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), RemovePlayerInfo(), OnUpdate(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, catch(), HandleRequest(), TradeBegin(), Perpetuum.RequestHandlers.Trades, if(), CheckTradersAndThrowIfFailed()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, AddAmount(), Perpetuum.Common, Update(), SubAmount(), CentralBank, ICentralBank

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, Perpetuum.AdminTool.ViewModels, var(), TotalIn(), RefreshAsync(), EconomyNicFlowViewModel(), catch(), CanRefresh()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, GetAll(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if(), catch(), CreateUnit()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, IsBlocking(), Perpetuum.Zones.Terrains.Materials.Plants, while(), ToDictionary(), PlantPhase, GetNextState(), if()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), catch(), AutoMarketOrdersViewModel(), OnIsLoadingChanged()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), typeof(), Perpetuum.Bootstrapper.Modules, GetCommands(), foreach(), CommandsModule

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, CollectComponentsFromIndustrialMissions(), SetTargetDefinition(), ToString(), SetComponentsFromRunningTargets(), ToDictionary(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemRedeem(), using(), if(), foreach()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, HandleRequest(), ItemShopBuy, Perpetuum.RequestHandlers, PerpetuumException(), if(), using()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, Start(), Update(), Stop(), WriteSessionCountToDb(), SessionCountWriter(), Perpetuum.Services.Sessions

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), OnAction(), Perpetuum.Modules, RemoteControlledDrillerModule(), AcceptVisitor(), DoExtractMinerals()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), AddSetThresholdViewModel(), foreach()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Find(), FindPositionWithinIsland(), if(), RandomPassablePositionFinder(), while(), Perpetuum.Zones.Finders.PositionFinders

### Community 844 - "Entity (Community 844)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), RenewMapping(), ReleaseMapping(), DeletePortMapAsync(), catch(), CreatePortMapAsync(), foreach()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), NpcSafeSpawnPointsRepository(), Update(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Add()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, SetCurrentWeather(), GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, if(), using(), Perpetuum.RequestHandlers, MineralScanResultMove, foreach(), HandleRequest()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Rollback(), Prepare(), SetValue(), Transactional, GetValue(), Commit(), Perpetuum.Data

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, IsAdminOrGm(), IsAny(), return(), switch(), Perpetuum, IsAnyPrivilegeSet()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), Stop(), Update(), InterzonePresenceManager(), foreach()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), if(), using(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem, HandleRequest()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, PerpetuumException(), LoadItemAndResearchKit(), return(), EndResearch(), if(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AcceptVisitor(), SetupEffect(), if(), Perpetuum.Modules.EffectModules, TargetBlinderModule(), AddProperty()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), Stop(), SessionManager(), if(), Add(), GetByCharacter(), GetByAccount()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, Open.Nat.Upnp, GetXmlDocument(), catch(), MappingException(), foreach(), BuildHttpWebRequest(), BuildMessageBody()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), if(), Perpetuum.Items.Templates, Get(), RobotTemplateReader, CreateRobotTemplateFromRecord()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), PerpetuumException(), GangSetLeader()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetPrimaryUpdateDelay(), SetLock(), BuildPath(), if(), CombatDroneAI(), while(), UpdatePrimaryTarget()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), ProduceDirection()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetRenewRequired(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), switch(), Unequip(), SetupEffect(), while()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): Effect.cs, Update(), EffectFactory(), Perpetuum.Zones.Effects, OnTick(), ApplyTo(), AppendToStream(), EffectEventHandler()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, if(), MarketInsertAverageForCF(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), foreach()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties, OptimalRangeProperty(), AddEffectModifier(), ApplyEffectModifiers()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), GetAll(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, IMineralNodeRepository, Delete()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsHostile(), Npc(), IsWalkable(), SearchForMissionOwnerAndSubmitKill(), SetEP(), EnqueueKill(), if()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, ResetLineOfSight(), UnitVisibility(), GetLineOfSight(), if(), ExpiringLosHolder()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GenerateMissionSpotsFromPositions(), foreach(), MissionSpot(), MissionSpotStat(), if(), GetTerminalPositionsFromZone(), GetRandomPointSpotsFromTargets()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, using(), StartAsync(), StartMission(), while(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, TechTreeService(), NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary(), GetInfo()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), foreach(), Spark, ToDictionary(), Perpetuum.Services.Sparks, DeleteRelatedExtensions()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, HasActivePresence(), Perpetuum.Zones.NpcSystem, GetAllActivePresences(), GetNextPresence(), GetActivePresence()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnSaveClick(), OnReloadClick(), RobotTemplateRelationsView(), while(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ILootGenerator, ISplittableLootGenerator, GetGenerators(), Perpetuum.Services.Looting, GetInfos(), Generate()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, if(), ToString(), Perpetuum.Zones.Locking.Locks, Equals(), UnitLock(), AcceptVisitor()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), TargetPoorestTile(), TryInvokeStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetRichestTile(), GetStrategy(), IndustrialTargetSelectionStrategy()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, foreach(), ReturnCorporationOwnderItems(), if(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), InsuranceDescription, ToString(), Perpetuum.Services.Insurance, InsurancePayOut(), if()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, if(), GetHashCode(), ToDictionary(), Perpetuum.Services.ExtensionService, Equals(), ExtensionBonus()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, if(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies, TeleportToAnotherZone(), Factory(), DoTeleport()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), IsValid(), TeleportDescription, Perpetuum.Zones.Teleporting, if(), GetRandomTargetPosition()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, CheckTradersAndThrowIfFailed(), HandleRequest(), TradeSetOffer(), lock(), Perpetuum.RequestHandlers.Trades, catch()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), if(), Perpetuum.Services.ExtensionService, Remove(), CharacterExtensions(), Clear()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, AddOrRefreshExisting(), IPseudoThreatManager, Remove(), AwardPseudoThreats(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, GetRespawnTime(), GetNextSpawnTime(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, ToString(), ToDictionary(), Update()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, LoadRuleByName(), LoadPlantRulesWithOverrides(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, if(), foreach()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Enter(), AttackHostile(), Update(), SelectPrimaryTarget(), ToActiveAI(), Exit(), Perpetuum.Zones.NpcSystem.AI

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ToBool_is_true_only_above_zero(), Min_returns_the_lower_of_the_two(), Perpetuum.Tests.Unit, Max_returns_the_higher_of_the_two(), ValueTypeExtensionsTests, Clamp_int_bounds_the_value()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, foreach(), Perpetuum.Zones.NpcSystem.Flocks, Update(), LoadAllConfig(), PerpetuumException(), Get(), Insert()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, Invoke()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), PresenceLoad, Perpetuum.AdminTool.Npc, while(), PresenceRepository(), LoadAllAsync()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, HandleRequest(), CorporationRentHangar(), Perpetuum.RequestHandlers.Corporations, if(), using(), PerpetuumException()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, using(), CorporationVoteCast, if(), HandleRequest()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, CalculateKersValue(), CalculateAbsorbedDamage(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, TakeDamage(), while(), foreach()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), ZoneEnterQueueService(), while(), lock(), SendReplyCommand(), LoadPlayerAndSendReply(), if()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, if(), Clamp(), IsZero(), IsInRange(), Mix(), return(), IsApproximatelyEqual()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Initialize(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone(), AddResearchCost(), AddEnablerExtension(), AddTechTreeRow()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), InitializeComponent(), OnOkClick(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views, if()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, catch(), HandleRequest(), foreach(), Perpetuum.RequestHandlers, using(), DockAll()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), foreach(), if(), return(), IsRobotAllowed(), ChangeModule(), EquipModule()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest(), GangKick()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, if(), GenerateMineralNode(), VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), GetTargets(), OnTick(), if(), GangEffect

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), Stop(), using(), Start(), foreach(), catch(), Perpetuum.Accounting

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, EconomyInsuranceRepository(), while(), RecalculateAsync(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), LoadConfigAsync()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, AutoMarketTradeListViewModel(), AddItem(), Perpetuum.AdminTool.ViewModels, LoadAsync(), QueueSave(), Remove(), catch()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, return(), if(), GetTrainingCorporation(), TrainingDockingBase(), Perpetuum.Zones.Training, AcceptVisitor()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Load(), TranslationsViewModel(), TryAddLanguage(), Save(), TryAddKey(), Perpetuum.AdminTool.ViewModels, RemoveSelected()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks, using()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, Log(), if(), MissionTargetRewardCalculator(), PayReward(), PayQuantityAndReward(), PayAsMineral(), PayAsArtifact()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), TryDequeue(), Perpetuum.Collections, PriorityQueue(), while(), Enqueue()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, PerpetuumException(), using(), if(), ZonePutPlant, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, default(), action(), Perpetuum, while(), return(), for(), IsNullOrEmpty()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, MobileTeleportZoneMapCache(), Perpetuum.Zones.Teleporting, GetAll(), IMobileTeleportToZoneMap, GetDestinationZones(), foreach()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromCurrentTime(), Perpetuum.Services.Daytime, if(), GameTimeInfo(), GetDayState(), FromTime()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), foreach(), AddPresenceRowWindow(), InitializeComponent()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, GetRobotComponentExtensionBonus(), GetEnablerExtensions(), Perpetuum.Services.ExtensionService, GetExtensions(), GetCharacterDefaultExtensions()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, AddLanguageWindow(), if()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), Perpetuum.Services.Channels, Update(), IChannelRepository, Delete(), GetAll()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, BuildScanResultPacket(), OnTargetScanned(), if(), ScanItems(), Perpetuum.Zones.Scanning.Modules, UnitScannerModule, foreach()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RelocateItem(), ReloadItems(), RobotInventory, SendUpdateToOwnerAsync(), Perpetuum.Robots, AcceptVisitor(), AddItem()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, if(), EquipmentSetBonusResult(), foreach(), EquipmentSetBonusCalculator()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, BuildFilteredList(), while(), GetTierLabel(), return(), MatchesAnyRoot(), Perpetuum.AdminTool.Packages, CategoryFlagsMask()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockSnapshot, CreateNew(), FlockRow(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, ApplySnapshot()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow(), Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), OnCancelClick(), if()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Command(), ToString(), foreach(), if(), CheckArguments(), Perpetuum

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, GrowthState(), OnSpawned(), NPCBaseGrowthState(), NPCBaseSpawnState(), if(), for(), GrowSpawnState()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), Perpetuum.Services.MarketEngine, LogEventFormatter(), MarketTaxChangeLogger(), Format(), GetHistory()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, if(), Perpetuum.RequestHandlers.FittingPreset, foreach(), HandleRequest(), using(), FittingPresetApply()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), GenerateNoise(), if(), RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, foreach()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, GetMaximalQuantity(), LimitedCapacityContainer, CheckCapacityAndThrowIfFailed(), PerpetuumException(), Perpetuum.Containers, AcceptVisitor(), AddItem()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, DequeueAccountInfo(), SendQueueInfoToWaitingClients(), LoginQueueService(), SignInInfo(), lock(), while(), if()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, EnqueueProgressInfo(), Factory(), Perpetuum.Services.MissionEngine.MissionTargets, if(), AddKeys(), DeliveryHelper()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, CategoryFlagsCatalog(), if(), Entry(), Perpetuum.AdminTool.Entities, foreach(), Describe()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, InitializeComponent(), if(), SeasonWizardWindow(), Perpetuum.AdminTool.Views, OnFinishOrNextClick(), Close()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, DeleteTree(), Perpetuum.EntityFramework, LoadOrThrow(), ForceUpdate(), foreach(), DeleteTreeButNotRoot()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, SetStart(), Reset(), Update(), Start(), TimeKeeper(), Perpetuum.Timers

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), CreateNew(), Perpetuum.AdminTool.Templates, RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), ApplySnapshot()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), if(), ExtensionRevert, foreach()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI(), ToHunterApproachAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterDroneAI()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, Perpetuum.RequestHandlers.Corporations, using(), PerpetuumException(), CorporationVolunteerForCeo(), if(), HandleRequest()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, if(), Visit(), Update(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI, ModuleActivator()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SAPRelic, SetOutpost(), PopRelic(), if(), Perpetuum.Services.Relics, BuildAndAddToZone()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, AddSetMemberWindow(), OnAddClick(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views, if()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, if(), Perpetuum.Containers, return(), Create(), InfiniteBoxContainer, AcceptVisitor()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): Coin.cs, Perpetuum.Services.ItemShop, PerpetuumException(), RemoveFromContainer(), if(), CreateASICoin(), AddInfoToDictionary(), CreateTMCoin()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, AddProperty(), if(), ModifyValueByReactorRadiation(), Perpetuum.Modules, EnergyDispersionModule(), EnergyDispersionEventArgs()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, if(), SetupEffect(), MineDetectorModule(), Perpetuum.Modules.EffectModules, AcceptVisitor(), AddProperty()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, foreach(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update(), MarketRobotPriceWriter(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, PerpetuumException(), Visit(), MissionLocation(), UpdatePositionById(), GetSolvableRandomMissionsAtLocation(), GetRaceSpecificCoinDefinition(), if()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, AcceptSocketCallback(), ListenerHelper(), if(), Perpetuum.Network, Start(), catch()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, GetBalance(), CorporationWallet(), OnBalanceUpdating(), OnCommited(), SetBalance(), Perpetuum.Groups.Corporations

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), Update(), foreach(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets, ApplySetEffect()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, for(), if(), ProcessStuff(), ProcessEnquedAreas(), Init(), PBSHighwayHandler(), foreach()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactInfo(), CreateArtifactFromRecord(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, if(), GetArtifactLoots()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, if(), ProductionAbort(), Perpetuum.Accounting.Characters, MissionForceAbort(), CleanUp(), CharacterCleaner()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, if(), SetupEffect(), Perpetuum.Modules, SupportRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), GetAll(), Get(), Perpetuum.Accounting.Characters, CharacterProfileRepository, CreateCharacterProfileFromRecord()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, ApplySnapshot(), NpcLootSnapshot, Perpetuum.AdminTool.Loot, CreateNew(), RefreshOriginalFromCurrent(), NpcLootRow()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.25
Nodes (8): Mapping.cs, GetHashCode(), Equals(), ShoundRenew(), switch(), Open.Nat, IsExpired(), ToString()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, NotImplementedException(), GetAll(), Remove(), Perpetuum, CachedReadOnlyRepository(), Get()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Factory(), Update(), LoadAll(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences, _presenceFactory(), GetPresences()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Perpetuum.Common.Loggers, LogMessage(), Format(), ChatLoggerFactory(), ChatLogEvent(), ChatLogFormatter

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, Perpetuum.Containers.SystemContainers, if(), SystemContainer(), GetByName(), return(), AcceptVisitor()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithAttacker(), if(), WithSourcePosition(), WithDamage(), WithFalloff(), WithOptimalRange(), WithExplosionRadius()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, HasFlags(), Perpetuum.Zones.Terrains, return(), SetFlags(), BlockingInfo(), Equals()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository, GetAll(), Update(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Add()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, foreach(), CollectCoreConsumption(), OnApplyEffect(), GetTargetUnits(), PBSEffectEmitter, Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), ToString(), AppendToPacket(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, AcceptVisitor(), if(), SetupEffect(), TargetPainterModule(), Perpetuum.Modules.EffectModules, AddProperty()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, Perpetuum.AdminTool.Views, while(), OnAddClick(), OnSaveClick(), OnReloadClick(), InitializeComponent(), NpcLootView()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, if(), Perpetuum.Zones.Teleporting.Strategies, TeleportWithinZone(), Factory(), catch(), DoTeleportAsync()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreateIZGroupFromRecord(), GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, foreach(), CreatePresenceConfigurationFromRecord()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, GangDelete(), using(), if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel(), foreach(), if(), Perpetuum.AdminTool.ViewModels, ComposeValue(), BitItem()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Get(), FlushCache(), RemoveFromCache(), LoadCorporateInfo(), ToDictionary(), Perpetuum.Groups.Corporations, GetAnyInfoDictionary()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, return(), Perpetuum.AdminTool.Export, while(), PartRef(), var(), ExportAsync(), ParsePartIds()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, CorporationLogger(), SetMemberRole(), WriteLogEventToDb(), GetHistory(), Perpetuum.Groups.Corporations.Loggers, Factory()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CanUseAndCheckError(), GetUseResult(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch(), CheckErrorAndOmitSwitchActive()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, MarketBuyItem(), using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, if(), ActivityEvent()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, switch(), Load(), return(), NpcsModule, if()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, GetAll(), Perpetuum.Accounting, if(), CreateMtProductFromRecord(), Get()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, DamageTakenEventArgs, CombatEventArgs, SensorDampenerEventArgs, KillingBlowEventArgs, Perpetuum.Zones.DamageProcessors, DemobilizerEventArgs

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, Perpetuum.Modules, if(), RemoteControlledHarvesterModule(), OnAction(), DoHarvesting(), AcceptVisitor()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Perpetuum.Groups.Corporations, Insert(), Update(), NotImplementedException(), CreateVolunteerCEOFromRecord(), Get(), Delete()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, AcceptVisitor(), CreateSuccessBeam(), OnPeriodOver(), using(), CreateInteractionBeam(), Perpetuum.Services.MissionEngine.MissionStructures, catch()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), if(), HandleRequest(), GetMissionLog()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, in(), LogsToDictionary(), SaveToDb(), Perpetuum.Containers, ContainerLogEntry, and(), ClearLog()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), if(), HunterSelfDestructAI(), Enter()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.25
Nodes (8): Robot.cs, InitComponents(), GetRobotComponent(), if(), ResetTimer(), StopAllModules(), CheckEnergySystemAndThrowIfFailed(), foreach()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePlaceWall, for()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), AddSetThresholdWindow(), if()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), ValidatePlayer(), VisitTeleport(), TeleportPlayerValidator(), VisitMobileTeleport(), switch(), if()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick(), foreach(), AddFlockRowWindow(), InitializeComponent()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToString(), ToDictionary(), WithRole(), HasRole(), ChannelMember(), Perpetuum.Services.Channels

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), public(), if(), DiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 825 - "Entity (Community 825)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, AddVolunteer(), Perpetuum.Groups.Corporations, ClearVolunteer(), using(), TakeOverCeoRole(), GetVolunteer(), catch()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, Perpetuum.Zones.Terrains, GetValue(), SetArea(), SetValue(), ILayer, GetArea()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), if(), PerpetuumException(), GangSetRole()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), LotteryItem(), WeightInfo(), Perpetuum.Items, AcceptVisitor(), if()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), PerpetuumException(), Undock, CheckUndockConditionsAndThrowIfFailed()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), Sender(), if(), AddSafeSpawnPoint()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Stop(), while(), RemoveProcess(), UpdateLoop(), Start(), Perpetuum.Threading.Process, AddProcess()

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendPacket(), ToCharacters(), Perpetuum.Players.ExtensionMethods, SendStartProgressBar(), SendEndProgressBar(), foreach()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, HandleRequest(), using(), if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), ZoneDecorDelete

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, InsuranceHelper(), return(), IsInsured(), SendInsuranceListToCharacter(), if(), DeleteAndInform(), DeleteInsurance()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using(), SparkTeleportSet(), PerpetuumException(), if()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel(), BuildSnapshot(), Save(), var(), TestAsync(), Perpetuum.AdminTool.ViewModels

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, NamedParameter(), foreach(), EntitiesModule, InitItems()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, MineralScanResult(), ToItem(), ToString(), ToDictionary(), ToPacket(), Perpetuum.Zones.Scanning.Results

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, if(), Perpetuum.Modules, SetupEffect(), IndustrialRemoteControllerModule(), AddProperty(), CreateAndConfigureRcu()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, IRoamingPresence, OnSpawned(), Log(), Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), RoamingPresence()

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Stop(), Perpetuum.Threading.Process, Update(), Start(), AnonymousProcess(), Create()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetServerPosition(), Perpetuum.Zones.Decors, GetHomogeneousPosition(), ToDictionary(), FindQuaternionRotationAndMirror(), FindQuaternionRotation(), DecorDescription

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, if(), Update(), TimerAction(), Perpetuum.Timers, _action(), CreateWithRandom()

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, OpenSettings(), LoginAsync(), switch(), Perpetuum.AdminTool.ViewModels, LoginViewModel(), Cancel()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialExtensionBonus(), return(), foreach(), GetFacilityInfo(), GetAdditiveComponent()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, SetValue(), OnAltitudeUpdated(), return(), if(), CalculateSlope(), OnAltitudeAreaUpdated()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), if(), IsInRange(), Perpetuum, GetAngle(), for()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, using(), MineralScanResultDelete, HandleRequest(), if(), foreach()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, ApplySnapshot(), PresenceRow(), CreateNew(), RefreshOriginalFromCurrent(), PresenceSnapshot, Perpetuum.AdminTool.Npc

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd(), SendRobotTemplateListWhenTransactionCompleted(), using(), if(), HandleRequest()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), ResetDecayTimer(), OutpostDecay(), Perpetuum.Zones.Intrusion, if(), DoDecay()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, Perpetuum.AdminTool.NewItem, SuggestName(), OnDefinitionNameChanged(), SuggestDescriptionToken(), OnCategoryFlagsChanged(), LoadFromClone(), BasicPanelViewModel()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, using(), CheckFieldTerminalRange()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException(), using(), CreateCorporationHangarStorage(), HandleRequest()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, foreach(), Perpetuum.Zones.Scanning.Scanners, using(), CreateArtifactScanner(), Visit(), BuildScanArtifactResultPacket()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): Logger.cs, Logger(), DebugWarning(), DebugInfo(), Error(), Exception(), Perpetuum.Log

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, SetLoots(), using(), PopRelic(), if(), incrementLifeSpan(), SetAlive()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty(), Perpetuum.Modules, SetupEffect()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels, OnFilterChanged(), CategoryFlagsPickerViewModel()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Perpetuum, Factory, if(), TryCreate(), RegisterCreator()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, Contains(), CopyTo(), TryGetValue(), ContainsKey(), Clear()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Perpetuum.AdminTool.Settings, Save(), Load(), if(), AppSettingsStore

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, HasValue(), if(), TranslationRow, OnPropertyChanged(), Perpetuum.AdminTool.Translations

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, GetTrade(), ClearTrade(), AddTrade(), ITradeService, Perpetuum.Services.Trading

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationSetMembersNeutral(), foreach()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Exit(), ToRetreatCombatDroneAI(), ToAggressorAI(), Update(), UpdateHostile(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, Perpetuum.RequestHandlers.Missions, MissionFlush(), using(), HandleRequest(), foreach()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, GetAllByCharacter(), Convert(), Converter, DeleteFromDb(), Perpetuum.Groups.Corporations.Applications, InsertToDb()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, if(), GathererModule(), OnGathererMaterial(), CalculateEp()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), OnApplyingEffect(), CanApplyEffect(), SetupEffect()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveEnablerExtension(), if(), RemoveTechTreeRow(), RemoveResearchCost(), HasDuplicatePointTypes(), foreach()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, OnSubscribe(), GetCurrentDayTime(), if(), Subscribe(), Update(), Perpetuum.Services.Daytime

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), CanApplyEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, OnError(), AcceptVisitor()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, HandleRequest(), ExtensionBuyEpBoost(), Perpetuum.RequestHandlers.Extensions, using(), if()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder(), TryUseStrategy()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionLineStart(), if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic(), if(), ArenaRelic

### Community 968 - "Entity (Community 968)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, Perpetuum.Services.MarketEngine, IsVisible(), CreateCollector(), GetBaseEid(), GetAveragePriceByMarket(), InsertAveragePrice()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AddProperty(), ModifyValueByReactorRadiation(), AcceptVisitor(), OnAction(), Perpetuum.Modules, OnError()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), Perpetuum.IO, CreatePath(), CreateLayerPath(), MoveLayerFile()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, Pack(), foreach(), ItemPacker, if(), PerpetuumException()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRefinery, OutpostPrototyper, OutpostResearchLab, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostMill

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), MissionReset(), Perpetuum.RequestHandlers.Missions, if(), using()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Update(), foreach(), TimerList, Perpetuum.Timers, Add()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, PerpetuumException(), NotImplementedException(), if(), foreach(), GangRepository(), InsertMember()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, CorporationInviteReply(), using(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, Perpetuum.RequestHandlers.Zone, ProximityProbeRemove, using(), HandleRequest(), if()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnAddClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), Arm(), Detonate(), Perpetuum.Zones.Effects, IsArmed()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), IThreatManager, Remove(), Clear()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), GatewayAddresses(), Open.Nat.Utils, UnicastAddresses(), IIPAddressesProvider

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, if(), HasActivePresence(), GetAllActivePresences(), GetActivePresence()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, Perpetuum.Host, catch(), HostStateService, OnStateChanged(), if()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 875 - "Entity (Community 875)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, IncrementPlayerScore(), OnDamageTaken(), IncrementNpcScore(), OnTakeOver(), Perpetuum.Zones.Intrusion, foreach()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, CharacterGetProfiles(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), foreach()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, await(), InitializeComponent(), Perpetuum.AdminTool.Views, EconomyNicFlowView(), OnFirstLoaded()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), EconomyInsuranceView(), if(), OnLoaded()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), HarvestLogEntry, EnqueueHarvestLog(), while(), Perpetuum.Zones, Update()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, SeasonDetailView(), InitializeComponent(), Perpetuum.AdminTool.Views, OnBackClick(), while()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckCombatState(), CheckContainerType(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Stop(), RemoveInvite(), foreach(), Perpetuum.Groups.Gangs, GetInvites(), OnGangDisbanded()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentTake, TakeTransportAssignment(), using()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), using(), HandleRequest(), IntrusionSetDefenseThreshold, Perpetuum.RequestHandlers.Intrusion

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, NodeUnlocked(), ITechTreeService, GetUnlockedNodes(), Perpetuum.Services.TechTree, AddInfoToDictionary()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, GetUnlockedNodes(), CachedTechTreeService(), AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, UpdateProperty(), ArmorRepairerBaseModule(), ArmorRepairModule(), Perpetuum.Modules, AddProperty(), AcceptVisitor()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, ConsumeAmmo(), CoreBoosterModule(), Perpetuum.Modules, OnAction(), if()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, if(), Perpetuum.Zones.Effects, OnTick(), InvulnerableEffect, OnRemoved()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, PBSRenameNode, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, if(), Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), PackagesView()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionDeliver()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), foreach(), Exception(), Discover(), if(), catch()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), GetMaxRegisteredCount(), Perpetuum.Zones.PBS, ReloadRegistration(), GetRegisteredCharacters()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), OfNullableInt(), Identifier(), Of(), Perpetuum.AdminTool.Editing

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), Build(), CombatPrimaryLockSelectionStrategySelector()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), NpcAddSafeSpawnPoint, using()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, GetDamageBuilder(), FirearmWeaponModule(), Perpetuum.Modules.Weapons, AddProperty(), CheckAccuracy()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), ProductionLineSetRounds(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetTargetTeleport(), SetType(), TeleportDescriptionBuilder(), SetSourceTeleport(), SetTargetZone(), SetSourceZone()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), IsBetween(), FromDelta(), ToString(), return(), Perpetuum

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, IIndustrialValueManager, Contains(), Clear(), Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, SetActivePresence(), Perpetuum.Zones.NpcSystem, INpcPresence, IsActivePresence(), DeactivatePresence()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, CreateSparksListMessage(), SetSparkState(), CreateUnlockedSparkFromRecord(), UnlockSpark(), SparkHelper(), if()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateRequestHandler(), HandleRequest(), SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRename(), if(), PerpetuumException()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, if(), AccountGet(), HandleRequest()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, LoadSettingsFromFile(), if(), foreach(), Perpetuum.Common, SettingsLoader()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, using(), TechTreeResearch

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnError(), Perpetuum.Modules, OnAction(), AddProperty(), AcceptVisitor(), ModifyValueByReactorRadiation()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, return(), InsuranceBuy(), InsuraceFacility(), foreach(), GetInsurancePrice(), if()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException(), ZoneDrawBlockingByEid()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if(), AcceptVisitor(), ArmorHardenerModule

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, switch(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, using(), TryGetRobotFromZone()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Repair(), Perpetuum.Items, Visit(), ItemRepairer, foreach()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, ListEnvironmentDescriptions(), IEnvironmentHandler, CollectEnvironmentFromPosition(), SampleEnvironment(), Perpetuum.Zones.Environments

### Community 881 - "Entity (Community 881)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, MissionTargetInProgress(), WriteSuccessLog(), PerpetuumException(), if(), Advance_SimpleTarget(), AdvanceTarget_WithQuantity()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, InDoubt(), Commit(), Perpetuum.Data, Rollback(), Prepare(), _onCommit()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, while(), Factory(), Perpetuum.Zones, Update(), EnqueueMiningLog()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, SendDrawFunctionFinished(), GenerateRandomPointsOnly(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), PlaceOneType()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, HandleRequest(), using(), if(), ProductionRemoveFacility(), Perpetuum.RequestHandlers.Production

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, catch(), foreach(), Perpetuum.Data, FindUnsupportedKeywords(), if()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, if(), MissionStart(), Perpetuum.RequestHandlers.Missions, using(), HandleRequest()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), IsAdminCommand(), Perpetuum.Services.Channels.ChatCommands, commandMethod(), CommandDelegate(), IsAdmin()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Open.Nat.Discovery, AnalyseReceivedResponse(), ISearcher, Search(), Receive()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, PopulateModulePicks(), while(), OnModuleDefinitionChanged(), RobotTemplateSlotViewModel(), Perpetuum.AdminTool.ViewModels, CategoryFlagsMask()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), PassiveHackingSAP(), if(), foreach(), CheckInactivePlayers(), UpdatePlayerScores()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), ToPlayerOrGetOwnerPlayer(), Perpetuum.Zones, GetPlayer(), GetPlayerOrThrow(), SendMessageToPlayers()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, Perpetuum.RequestHandlers.Zone, KioskInfo, PerpetuumException(), HandleRequest(), if()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), Perpetuum, action(), for(), if()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneItemShopList, PerpetuumException(), if()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, PerpetuumException(), Perpetuum.RequestHandlers, LoadAccount(), if(), SignInSteam()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, OnSpawning(), ExpireWave(), CheckReinforcements(), DoSpawning(), DoBeams(), if()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets, MarketFlush(), using()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel(), Refresh(), LoadAsync()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, if(), HandleRequest(), CorporationHangarSetAccess, using(), Perpetuum.RequestHandlers.Corporations

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), SapAttackersRepository

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, PresenceFlocksViewModel(), ReloadAsync(), foreach(), catch(), Perpetuum.AdminTool.ViewModels

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), SelectRandomFlockByPresence(), Perpetuum.Zones.NpcSystem.Presences, if(), foreach()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository(), Delete(), Insert(), Update(), Perpetuum.Zones.ZoneEntityRepositories

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddWithStack(), AddMany(), Perpetuum.Services.Looting, if(), foreach()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, Perpetuum.Modules.EffectModules, AddProperty(), StealthModule(), SetupEffect(), CalculateCorePerTick()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, GetInfos(), foreach(), CompositeLootGenerator(), Perpetuum.Services.Looting, Generate()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, foreach(), catch(), ZoneDrawAllDecors, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentOpen, foreach()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Message(), ToString(), Perpetuum, ToBytes(), Parse()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, if(), Perpetuum.Zones.Teleporting, TeleportWorldTargetHelper(), GetWorldTargets(), foreach()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileWorldTeleport(), VisitTeleport(), VisitMobileStrongholdTeleport(), VisitMobileTeleport(), Perpetuum.Zones.Teleporting

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), Perpetuum.RequestHandlers.Socials, HandleRequest(), if(), SocialDeleteFriend

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, RespecToken, Activate(), if(), Perpetuum.Items, PerpetuumException()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), ServerWideEpBooster, Perpetuum.Items, Initialize(), AddProperty()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), GetDefinitionConfigDict(), HandleRequest(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, OnPropertyChanged(), RebuildPickItems(), RefreshFilter(), foreach(), catch(), if()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), Perpetuum.Zones.Artifacts.Generators.Loot, TrainingArtifactLootGenerator(), GenerateLoot(), ArtifactLootItems()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Get(), CharacterFittingPresetRepository(), GetAll(), Perpetuum.Robots.Fitting, Insert()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterCheckNick()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, Perpetuum.RequestHandlers.AdminTools, if(), AccountOpenCreate(), PerpetuumException(), HandleRequest()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, Perpetuum.Accounting.Characters, if(), foreach(), GetCharacterIDs(), ToCharacter()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), ForceDockAdmin(), ForceDock

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices(), GetNodes(), GetGroupInfos()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), HandleRequest(), IntrusionSAPGetItemInfo, if()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, if(), while(), Update(), fixed()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, if(), GetFinishedAndLastMissions(), SelectAndStartRandomMission(), PerpetuumException(), SelectAndStartConfigMission(), TriggeredMissionStart()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), if(), GetBossInfoByFlockID(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if(), HandleRequest(), AccountBan()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, OnTick(), SetCorePerTick(), Perpetuum.Zones.Effects, if(), CoTEffect

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, GetEnumDictionary(), foreach(), DistanceConstants, if()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, CreateUnit(), GetAllPublicDockingBases(), UnitHelper(), return(), DockingBaseHelper(), if()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), LevelTerraformingOperation(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, using(), if(), foreach(), CleanEnvironmentWithMirrorAndTurns(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Factory(), Perpetuum.Services.ProductionEngine, WriteToSql(), Init(), ToDictionary(), for()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, TransferItems(), SendFinishCommand(), GetItems(), SetOffer(), Factory()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), foreach(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), MarketGetDefinitionAveragePrice(), if(), Perpetuum.RequestHandlers.Markets, PerpetuumException()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, SendMailStatusAsync(), ExpiringPBSDockingBase(), if(), OnFirst(), using(), BuildStatusMessage()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), if(), HandleRequest(), Perpetuum.RequestHandlers.Channels, foreach()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AddOrRefreshExisting(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), AwardPseudoThreats(), if()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, Perpetuum.RequestHandlers, HandleRequest(), if(), using()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), if(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), if()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, using(), ZoneForceDeconstruct, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), BaseGetMyItems(), if(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, if(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, foreach(), ActivityTypeOption(), if(), ScoringModeOption(), ValidateStep1(), OnPropertyChanged()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), EventListenerService(), if(), lock(), NotifyListeners(), catch()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), GangInvite()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, CompareTo(), VisitOreLayer(), while(), VisitGravelLayer(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Perpetuum.Services.MarketEngine, GetProfitingOwner(), if(), Visit(), ProfitingOwnerSelector

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationSearch

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), OnTargetDefinitionIdChanged()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, CharacterDelete(), HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Characters

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), Perpetuum.ExportedTypes, EntityAttributeFlags(), HasFlag(), return()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), Perpetuum.RequestHandlers.Characters, HandleRequest(), LoadCwData(), CreateCharacterWizardData()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, AddPresence(), IPresenceManager, GetPresences()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), Update(), Perpetuum.Threading.Process, IProcess, Start()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, PBSSetReimburseInfo, Perpetuum.RequestHandlers, if(), using(), HandleRequest()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), if(), HandleRequest(), PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, PerpetuumException(), if(), HandleRequest(), ZoneGetZoneObjectDebugInfo(), Perpetuum.RequestHandlers

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, AutoMarketView(), if(), OnFirstLoaded(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnNameChanged(), OnItemCountChanged(), OnSeasonCountChanged(), Perpetuum.AdminTool.Packages, OnPropertyChanged()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator(), IntIDGenerator(), CreateLongIDGenerator(), CreateIntIDGenerator()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, while(), foreach(), for(), CreateTerrainDataFilename(), LayerFileIO(), if()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), Perpetuum.RequestHandlers, ProximityProbeRegisterSet(), using(), HandleRequest()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), if(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, Perpetuum.Services.HighScores, UpdateHighScore(), GetHighScores(), GetCharacterHighScores(), IHighScoreService

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, EnumIntConverter, ConvertBack(), Perpetuum.AdminTool.Common, if(), Convert()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), foreach()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, NewTemplateWindow(), InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, OnCreateClick()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, NeuralyzerModule(), OnAction(), Perpetuum.Modules, if(), foreach()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, ZoneArtifactRepository(), values(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), DeleteArtifact()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onNext(), _onError(), Perpetuum.Reactive, _onCompleted(), AnonymousObserver()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using(), ZoneSetReinforceCounter

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, Perpetuum.Zones, return(), GetNameByZoneId(), ZoneStorage, Get()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, if(), foreach(), SelectMany(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, FeedWithItems(), ToDictionary(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), GetDebugInfo(), CoreFromEnergyWell()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Update(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Delete()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, Perpetuum, PerpetuumException(), Check(), if(), Argument()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), AcceptVisitor(), if(), GetKioskInfo()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), Average(), Divide(), DivideTicks(), Max(), Perpetuum

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), if(), Perpetuum.RequestHandlers.Socials, SocialBlockFriend, HandleRequest()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, Perpetuum.Tests.Integration.Infrastructure, InvalidOperationException(), if(), DatabaseFixture(), OpenConnection()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), foreach(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), OnSpawned()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), ForceFactionStandings(), Perpetuum.RequestHandlers.Standings, using(), foreach()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository, Perpetuum.Robots.EquipmentSets

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, if(), FromRecord(), Perpetuum.Services.MissionEngine.Missions, InsertToDb(), MissionResolveInfo

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, CreateFlockConfigurationBuilder(), LoadFlocks(), for(), _flockConfigurationBuilderFactory(), Perpetuum.Zones.NpcSystem.Presences, DirectPresence()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), using(), if(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), GetArtifactInfo(), GetArtifactLoots(), IArtifactReader

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, IGangInviteService, Perpetuum.Groups.Gangs, RemoveInvite(), GetInvites(), AddInvite()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), if(), ZoneSetLayerWithBitMap(), using(), Perpetuum.RequestHandlers.Zone

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, HandleRequest(), if()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), NpcReinforcementSpawner(), CleanupAllAttackers(), if(), foreach(), SpreadAggro()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetTerritoryVisibility, HandleRequest(), if()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, LeaveChannel(), ChannelManager(), DiscordIntegrationMessage(), UpdateChannel(), foreach(), if()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, OnUnitsFound(), GetNoticedUnits(), AcceptVisitor(), ProximityProbe, UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, ShowPackagesPanel(), catch(), NewSeason(), OnPropertyChanged(), NavigateToSeason(), LoadAsync()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), catch(), foreach(), MarketGetInfo

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), foreach(), for(), FindMyStructure(), switch(), if()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), InitializeComponent()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, foreach(), EnergyStateFactory(), if(), PBSArmorRepairerNode(), WarmUpEnergyState(), ActiveEnergyState()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), BodyPullThreatHelper(), ProcessNpcThreats(), Visit(), Perpetuum.Zones.NpcSystem.AI

### Community 921 - "Entity (Community 921)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), if(), DeleteAllRegistered(), ToDictionary(), CorporationDocument(), CorporationDocumentConfig()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, BuildCommand(), Log(), if(), PerpetuumException()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles, using()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), using(), FittingPresetDelete

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, HandleRequest(), ZoneRestoreOriginalGamma, for(), Perpetuum.RequestHandlers.Zone, if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, Get(), GetBySteamId(), IAccountRepository, GetAccessLevel()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick(), InitializeComponent(), AttributeFlagsPickerWindow()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, AcceptVisitor(), if(), GetTeleportDescriptions(), ToDictionary()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountUnban(), if(), HandleRequest()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.29
Nodes (7): IState.cs, _onUpdate(), Create(), IState, _onEnter(), _onExit(), Perpetuum.StateMachines

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarPayRent

### Community 864 - "Entity (Community 864)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, Perpetuum.Modules, DoHarvesting(), if(), catch(), CreateBeam(), LargeHarvesterModule()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, GoodiePack, for(), Perpetuum.Services.Relay, ToDictionary(), if()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, GetAll(), Insert(), UpdateActive()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), AnonymousDisposable(), Perpetuum.Threading, Dispose(), if()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest(), catch()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, SendAllPresetsToCharacter(), FittingPresetSave(), using(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), ApplyRobotPropertyModifiers(), if(), OnUpdateProperty(), Module(), foreach()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), InitializeComponent(), OnCancelClick(), NewEntityWindow()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, Delete(), GetAllByPresence(), GetAll(), FlockConfigurationRepository(), if(), cast()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, if(), DisplaySlopesFromBuffer(), CalculateBufferOffset(), ExecuteTerraforming(), FillBufferWithCurrentAltitude(), return()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), Perpetuum.Groups.Gangs, RemoveInvitesByGang(), GetInvite(), foreach()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, AddEffect(), OnEnterZone(), Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), IZoneEffectHandler

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Perpetuum.Zones.NpcSystem.AI, ToHomeAI(), ToAggressorAI(), FillModuleActivators(), Update(), Enter()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, InitializeComponent(), OnCancelClick(), ConfirmSqlWindow(), Perpetuum.AdminTool.Views, OnConfirmClick()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByCharacter(), ISparkTeleportRepository, GetCommon(), GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), GetMyKillReports, HandleRequest(), switch(), Perpetuum.RequestHandlers

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, ILootService, GetNpcLootInfos(), GetIntrusionLootInfos(), GetFlockLootInfos()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, ProductionInsuranceBuy(), Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), if(), IsDetected(), UpdateVisibility(), CheckDeploymentAndThrow(), GetThis()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), ExportScriptViewModel(), CopyToClipboard(), Perpetuum.AdminTool.Export, if()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, InitializeComponent(), OnCloseClick(), PresenceFlocksWindow(), Perpetuum.AdminTool.Views, OnReloadClick()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), Clear(), ChangeQueue, AddNewEntityName(), Perpetuum.AdminTool.Editing

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, while(), Update(), RiftSpawnPositionFinder(), Perpetuum.Services.RiftSystem, if(), OnRiftRemovedFromZone()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, InsuranceQueryTests, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data, The_insurance_prices_query_runs_and_returns_the_expected_columns(), The_insurance_price_recalculation_procedure_exists()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, for(), GetAltitude(), LOSResult, Perpetuum.Zones, LineOfSight(), CylinderIntersection()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, if(), BuildCommand(), CorporationTransactionLogger, values(), Perpetuum.Groups.Corporations

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), HandleRequest(), NpcSetSafeSpawnPoint

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), foreach(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, RespawnAllDeadNpcs(), NormalFlock(), ModifyRespawnMultiplier(), Log(), CreateMemberInZone(), if()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), Perpetuum.RequestHandlers, HandleRequest(), if(), BaseListFacilities()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), IsBlocked(), DamageToPlantOnArea(), if(), for(), ClearPlantBlocking()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, WithIDGenerator(), FromDictionary(), Perpetuum.Zones.NpcSystem.Flocks, SetHomeRange(), Factory(), action()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, GetHighScores(), Perpetuum.Services.HighScores, GetCharacterHighScores(), HighScoreService, where(), UpdateHighScore()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), TerrainDegradeOperation(), DoTerraform(), Prepare(), Perpetuum.Zones.Terrains.Terraforming

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), CheckStanding(), GetAll(), ItemShop(), if(), UpdateGlobalPurchaseCount()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, CreateEffect(), Perpetuum.Modules.EffectModules, GetProperties(), ShieldHardenerModule(), UpdateAllProperties()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), The_connection_string_comes_from_perpetuum_ini(), Perpetuum.Tests.Integration.Infrastructure

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, AccountDelete(), HandleRequest(), PerpetuumException(), if(), Perpetuum.RequestHandlers.AdminTools

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, GetCalibrationDefaults(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), RandomResearchKit(), if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow(), OnAddClick(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), WithPosition(), WithDuration(), if(), BeamBuilder(), WithTargetPosition()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, return(), ToGenxyString(), Position(), EntityDefaultOptions(), Perpetuum.EntityFramework

### Community 883 - "Entity (Community 883)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, Execute(), ExecuteHelper(), DbQuery(), foreach(), if(), SetParameter()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Update(), ToHunterPatrolAI(), ToHunterRetreatAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterSelfDestructAI()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, if(), AcceptVisitor(), TerrainLock(), Equals(), Perpetuum.Zones.Locking.Locks

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, if(), ForceRemove(), GangInviteInfo(), Update(), Perpetuum.Groups.Gangs

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, _calculator(), HeuristicCalculator(), Calculate(), Perpetuum.PathFinders, Heuristic()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), Factory(), GetAverageWorldPriceByComponents(), GetDefaultPrice(), GetAveragePrice()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, Perpetuum.RequestHandlers, PerpetuumException(), AccountConfirmEmail(), if(), HandleRequest()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDead(), GetByTargetDefinition(), Perpetuum.Zones.PBS, ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), AcceptVisitor(), if(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, ConsumeAmmo(), Perpetuum.Modules.Terraforming, OnAction(), CreateBeam(), using()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), GetValueByPlantType(), ApplyEffectModifiers(), switch()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), TransactionLogEvent, Builder()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, OnSave(), OnConnectionCreated(), Init()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Perpetuum.Zones.Movements, Update(), NullMovement, Start()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, WallHealerDeployer(), if(), return(), InitMedicine(), DecreaseMedicineAmount()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, Convert(), ConvertBack(), InverseBoolConverter, Perpetuum.AdminTool.Common

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, MineralScanResultUploadFromItem, HandleRequest(), using()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerUpdated(), INotifyLayerUpdated, LayerAreaUpdated(), Perpetuum.Zones.Terrains

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, if(), GetEnablerExtensions(), GetAllRaceExtensions(), ExtensionReader(), GetCharacterDefaultExtensions()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Modify(), if(), ItemPropertyModifier(), switch(), Create()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), if(), CreateInfoDictionaryForProximityProbe(), GetVisibleUnits(), UpdateVisibility()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxLockedTargetsProperty(), if(), CalculateValue()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), Update(), ReturnToHomePosition(), ToAggressorAI()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrders(), if(), using(), Init(), catch()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), PBSActiveObjectAction(), Perpetuum.Zones.PBS, OnUpdate(), LazyInitCycleTime()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, MissionAbort(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, if(), AutoMarketRepository(), while(), new(), using()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, using(), Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), HandleRequest()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterTransferCredit, if()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCreate(), foreach()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, DirectionalScannerAmmo, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), if()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetReimburseInfo, SendReimburseInfo()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, RobotTemplateBuild(), Perpetuum.RequestHandlers.RobotTemplates, using(), HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSAPSubmitItem

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, Perpetuum.RequestHandlers.Mails, MailOpen, HandleRequest(), using()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailOpen, using()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnAreaUpdated(), OnUpdated(), for(), Layer(), OnUpdating()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), GetEffect(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetWeatherMessage()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneDrawBeam

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), if()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, HandleRequest(), using(), TransportAssignmentGiveUp, Perpetuum.RequestHandlers.TransportAssignments

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), Perpetuum.Items, CalibrationCapsuleRecord(), CalibrationProgramCapsule()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSFeedableInfo, if()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, PBSEnergyWell(), if(), foreach(), return(), SaveToDb()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), RemoteControlledTurretBehavior(), Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, return(), SetDecor(), if(), DecorHandler(), catch()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), UpdateSlope(), SlopeLayer(), CheckSlope(), for()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, GiveExtensionPointsService, Update(), DoGiveExtensionPointsToAccounts(), Perpetuum.Services.ExtensionService, WasExtensionPointsCheckToday()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, lock(), ProcessDamage(), DamageProcessor(), if(), OnRequipUnit()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Generate(), GetInfos(), NullLootGenerator, Perpetuum.Services.Looting

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, SocialService, if(), Perpetuum.Services.Social, GetCharacterSocial()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, if(), FieldReactorStabilizerEffectGenerator(), ApplyFieldEffect(), AddProperty(), GetTargetsByPosition()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, FieldEccmEffectGenerator(), AddProperty(), if(), GetTargetsByPosition(), ApplyFieldEffect()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, EffectPacketBuilder(), Build(), if()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSearch

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), RefreshThreat()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, RemoteControlledUnit, Perpetuum.Zones.RemoteControl, Initialize(), AddProperty()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert(), ConvertBack()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DrillerModule(), foreach(), CheckEnablerEffect(), if(), DoExtractMinerals()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), ContainerLogger(), if(), AddLogEntry(), foreach()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), foreach(), IsNullOrEmpty(), Perpetuum

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, LimitedBoxContainer, Perpetuum.Containers, AcceptVisitor(), if()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, RedeemableItemActivate(), using(), HandleRequest()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionUnrepairItem, using()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), TransferData()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, HandleRequest(), if(), GetRifts, Perpetuum.RequestHandlers.Zone

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), ZoneMakeGotoXY(), foreach(), Perpetuum.RequestHandlers.Zone

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, ZoneItemShopBuy, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, AddInvite(), GangInviteService(), Start(), if(), Update()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, if(), HandleRequest()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetMessage(), NpcMessage(), Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, CheckDockedState(), Perpetuum.Containers, Create(), IContainerAccessChecker, switch()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationPayOut, HandleRequest()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneNpcFlockSetParameter

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, Update(), foreach(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, Perpetuum.Services.Relay, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Scanner(), Factory()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, Activate(), AcceptVisitor(), GetTeleportDescriptions()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, GenxyWriter(), for(), WriteChar(), WriteHexInteger(), if()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, using(), PBSSetBaseDeconstruct, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), Init(), if(), EPBonusEventService(), Dispose()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), if(), ParseAdminCommand(), AdminCommandRouter(), TryInvokeCommand()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): Channel.cs, if(), GetMember(), SendToOne(), SendToAll(), Channel()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetRandomPosition(), GetCenter(), Point(), Ground(), Perpetuum

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, Update(), Perpetuum.Services, ArtifactRefresher, DoRefresh()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherEventListener(), WeatherMonitor(), _onNext(), Perpetuum.Services.Weather

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, ProcessManager(), if(), catch(), foreach(), StopProcess()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IsHostile(), EjectCargo(), IndustrialTurret(), if(), Kill()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), IBlobHandler, Perpetuum.Zones.Blobs, UpdateBlob()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Perpetuum.Zones.PBS, if(), Update(), PBSObjectSaver()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Visit(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases, SelectSpawnPosition()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, IBeamService, Clear(), Add(), Perpetuum.Zones.Beams

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetColor, using(), HandleRequest()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, using(), RequestInfiniteBox, Perpetuum.RequestHandlers, HandleRequest()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, switch(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearLayer

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), Observer, Subscribe(), Perpetuum.Reactive, OnError()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, OnDead(), if(), AppendTopScoresToPacket(), DestructionSAP(), GetWinnerCorporationEid()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToDictionary(), ToString()

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), for(), if(), using(), UpdateControlInfoWithinRange()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), FindNextRoamingPosition(), RunTask()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), foreach(), PresenceManager(), if(), AddPresence()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveChecker(), Dispose(), catch(), PlayerMoveCheckQueue(), if()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsTrue(), IsInRange(), ArgumentNullException(), IsNotNull(), Open.Nat.Utils

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), OnAmountChanged(), OnCreateBuybackOrdersChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, IsInAssignment(), if(), GetLootItems(), foreach(), PrintDebug()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, Dock, HandleRequest(), using()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, ZoneSOS()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ItemInfo(), MaterialInfo, ToItem()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), LoadMaterials(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Perpetuum.Units, ITaggable, Tag(), GetTagger()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, foreach(), ZoneExtensions, FindContainerOrThrow(), FindContainer()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, Perpetuum.Zones, ZoneManager, GetPlayer(), IZoneManager, TryGetPlayer()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Install(), lock(), Perpetuum.Tests.Infrastructure, if()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.33
Nodes (6): SessionID.cs, GetHashCode(), ToString(), if(), Perpetuum.Services.Sessions, int()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionFreeAllLockedEpByCommand()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Exception_is_recorded_as_an_exception_event(), Perpetuum.Tests.Unit, Info_is_recorded(), RecordingLoggerTests()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Shutdown(), Perpetuum.AdminTool

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, HandleRequest(), PBSSetEffect, using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), for(), foreach(), Query(), Perpetuum.Collections.Spatial

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, CalculateGridSize(), Grid, Size()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, HandleRequest(), Perpetuum.RequestHandlers, while(), using(), foreach()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), GenerateDeliveryHelpers(), DeliverMissionByRequest(), DeliverSingleMission(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), HandleRequest(), PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, HandleRequest(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, using()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor(), OnAction(), OnStateChanged()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountCreate()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Update(), foreach(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts, return()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, ISeasonService, Perpetuum.Services.Seasons, RecordActivity(), OnCharacterLogin()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, Perpetuum.Services.ProductionEngine.Facilities, OnPBSStopFacility(), OnPBSStartFacility(), using(), catch()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, MarketCleanUp(), Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, if(), CorporationMyStandings(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, ZoneKillNPlants, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, CustomRiftConfigReader(), CustomRiftConfig(), if(), GetById(), Destination()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToSimpleDictionary(), Perpetuum.Services.Mail, ToDetailedDictionary(), MassMail

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), FindSpawnPosition(), SpawnRift(), PveRiftSpawnPositionFinder(), RiftManager()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), GetAll(), Init(), Perpetuum.Items.Templates

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), ExtensionHistory()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetList, HandleRequest()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadAsync(), IN(), LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), if(), BaseGetInfo(), Perpetuum.RequestHandlers

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), Perpetuum.RequestHandlers, BaseSelect, HandleRequest()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcListSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), GetZoneInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, Perpetuum.RequestHandlers, GiftOpen(), HandleRequest(), using()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), AddNews, HandleRequest(), Perpetuum.RequestHandlers

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), ProximityProbeSetName()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocess(), using()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, EquipAmmo(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, catch(), SetKeepAlive(), fixed(), Perpetuum.Network

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), IsPassed(), Perpetuum.Timers, GlobalTimer()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, Perpetuum, FromLength(), GetHashCode(), return(), ToString()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), foreach(), DateTimeOffset(), Clear(), Perpetuum

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), HandleRequest(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), DefinitionConfig(), ToDictionary(), Perpetuum.EntityFramework

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, GoodiePackRedeem()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Account, Perpetuum.Accounting, ToDictionary(), ForceConfirmEmail()

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionLineDelete()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToEscortIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), Update(), ToEscortIndustrialDroneAI(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), GateDeployer(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitLiquidLayer(), VisitGravelLayer(), LayerVisitor, MineralLayerVisitor

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionResearch()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionEnabler()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneNpcFlockDelete()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, HandleRequest(), ZoneHealAllWalls, if(), Perpetuum.RequestHandlers.Zone

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), if(), ProductionHistory

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, if(), HandleRequest()

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange(), CheckContainerType()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSSetConnectionWeight

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), if(), MailUsedFolders

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, Initialize(), OnSummonSuccess(), NpcEgg

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), With(), WithDefinition(), Build(), SetID()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, if(), SentryTurretIdleAI()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, CorporationDeleteApplication, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Enter(), TurretAI(), ToActiveAI(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentCreate

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), Log(), switch(), Perpetuum.Log.Loggers

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSettingsGet

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), NpcLootRepository(), LoadAllAsync(), Perpetuum.AdminTool.Loot

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSiteSetEffectBonus, using()

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterList(), foreach()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, HandleCorporationCommand(), Perpetuum.Groups.Corporations, switch(), GetOrAddCorporation(), Factory()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, Perpetuum.Modules.EffectModules, DetectionModule(), SetupEffect(), AddProperty()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), FriendInfo(), Perpetuum.Services.Social, ToString()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, if(), Perpetuum.Services.Mail, TrackedMail, toDictionary()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, Update(), ServerInfoService(), if()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, LoadItem(), if(), LoadItemOrThrow(), PerpetuumException()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, Gift(), Open(), LootInfo()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), IPropertyModifierCollection, Perpetuum.Items, TryGetPropertyModifier()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Container, Perpetuum.Containers, GetOrThrow(), GetContainersWithItems()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), GetCredit(), ICharacterCreditService, Perpetuum.Accounting.Characters

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), if(), ReprocessQuery(), CollectReprocessSession(), RealMaxSlotsPerCharacter()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDocumentDelete

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, SoapClient(), if(), GetWebResponse(), InvokeAsync(), using()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RequestStarterRobot

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, if(), MarketAveragePriceEntry(), LoadAveragePrice()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), Perpetuum.Threading.Process, catch(), if(), Start()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadCategoryRowsAsync(), LoadAutoMarketRowsAsync(), var(), while(), Perpetuum.AdminTool.Economy

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawDecorEnvironment

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneDecorLock

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), if(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), Activate(), Perpetuum.Zones.Teleporting, ToDictionary(), AcceptVisitor()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, using(), CorporationTransfer, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, ConnectionSettings, if(), BuildConnectionString(), Perpetuum.AdminTool.Settings

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, Perpetuum.RequestHandlers.Characters, CharacterSetNote, HandleRequest(), if()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Perpetuum.Tests.Fakes, Log(), lock(), Clear()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, JumpAnywhere(), using(), HandleRequest()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, Load(), if(), Perpetuum.Bootstrapper.Modules

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), if(), TrainingKillSwitch, Perpetuum.Zones.Training

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): Zone.cs, if(), UpdateSessions(), MeasureUpdate(), UpdateUnits(), foreach()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), IRoamingPathFinder, FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, DirectPresenceConfiguration(), ToString()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Update(), ToEscortCombatDroneAI(), Enter()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, catch(), GetStaticZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterNickHistory, foreach()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, RandomFlockReader, Init(), GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, Perpetuum.Host.Requests, RequestHandlerProfiler(), HandleRequest()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), if(), Perpetuum.RequestHandlers.Channels

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MissionStartFromZone(), using()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), if(), ValidateMissionObjectLocations()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset, HandleRequest(), using()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, HandleRequest(), using(), PBSBreakConnection, Perpetuum.RequestHandlers.Zone.PBS

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), PriceCalculator(), if(), ItemPriceHelper(), Visit()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, EpForActivityDailyLog

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, ItemUnpacker, Visit(), Unpack()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), foreach(), CollectComponentsFromMission(), RandomCalibrationProgram(), if()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), _formater(), Format(), Perpetuum.Log.Formatters

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, GetHashCode(), if(), WriteLog(), AddWeight(), PBSConnection()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteStart, HandleRequest()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), if(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), Create(), ToDictionary(), Perpetuum.Items.Templates, Build()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, Perpetuum.Items.Templates, ToDictionary(), OnValidate(), OnBuild(), CreateFromDictionary()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, TryGetValidPosition(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, return(), ValidateMessage()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if(), DiscordIntegrationHandler()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Get(), Perpetuum.Services.ExtensionService

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStanding(), GetStandingForDefaultAlliances()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), CanDeploy(), AreaBombDeployer(), Perpetuum.Deployers

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MailMoveToFolder

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, VolunteerCEO, ToString(), ToDictionary()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, UpdateNews

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, Perpetuum.RequestHandlers.Zone, foreach(), ZoneRemoveByDefinition, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneUploadScanResult(), using()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), PBSGetTerritories, GenerateTerritoryDictionary(), foreach(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): StackTo.cs, catch(), foreach(), Perpetuum.RequestHandlers, HandleRequest(), StackTo

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), StackSelection, Perpetuum.RequestHandlers, HandleRequest()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, Perpetuum.Log.Loggers, _logger(), Log(), DelegateLogger()

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), using(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, Perpetuum.Services.Channels.ChatCommands, AdminCommandData, CommandArgs(), Create()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), Perpetuum.RequestHandlers, LoadAggregateInfos(), GetAggregateFields()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), IArtifactRepository

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Perpetuum.Units, WreckBeamBuilder(), GetWreckBeamType(), Build()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), ApplyFilter(), if(), CanRefresh(), OnOrderTypeFilterChanged()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, SetupEffect(), Perpetuum.Modules, AddProperty(), GangModule()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, LoadByPresenceAsync(), FlockLoad, FlockSummary, LoadAllAsync(), Perpetuum.AdminTool.Npc

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), foreach(), AddSetMemberViewModel()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetNodes(), Perpetuum.Services.TechTree, GetGroupInfos(), ITechTreeInfoService

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper(), GetStrongholdTargets(), Perpetuum.Zones.Teleporting, foreach()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, RobotEmpty

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, using(), TransportAssignmentCancel

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), CorporationRename(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Create(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, if(), GenerateArtifacts(), MissionArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), CorporationFittingPresetRepository(), GetAll()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), WarmUpenergyState(), ActiveEnergyState(), EnergyStateFactory(), if()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailSend, HandleRequest()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Insert(), Delete(), Update(), Perpetuum.Robots.Fitting, if()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, ArtifactLoot(), Perpetuum.Zones.Artifacts, GetLootItemBuilder()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MailDeleteFolder

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, IsPassable(), while(), Generate(), Build()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, FindClosestWalkable()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), Perpetuum.Services.ExtensionService, ToDictionary(), ExtensionInfo()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, CharacterIsOnline(), HandleRequest(), if(), Perpetuum.RequestHandlers.Characters

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, GetCredit(), CharacterCreditService, Perpetuum.Accounting.Characters, SetCredit()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), Ping

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, if(), HandleRequest(), CorporationBulletinModerate(), Perpetuum.RequestHandlers.Corporations

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, RedeemableItemList(), using(), HandleRequest()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, using(), RemoveMissionStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, if(), BuildCommand(), Perpetuum.Accounting.Characters

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, if(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), AcceptVisitor()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Threat(), ToString(), Multiply(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), if(), OnPeriodOver(), foreach(), RegisteredPlayer()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), Perpetuum.RequestHandlers, SignOut, HandleRequest()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, HandleRequest(), GangCreate(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, using(), ForceStanding()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), catch(), if(), foreach(), OnPropertyChanged()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), LoadAllSetsAsync(), Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadMembersAsync()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketStateRequestHandler(), GetMarketState()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), Translate(), AutoMarketStatisticsViewModel()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, GetLayerByType(), GetMaterialLayer(), Perpetuum.Zones.Terrains, ITerrain

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), ErrorPacketBuilder(), Build(), Perpetuum.Players

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), Perpetuum.Zones.Training.Reward, TrainingRewardRepository()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, return(), foreach(), if(), HasAccess(), CheckAllowedTypesForAddAndThrowIfFailed()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Perpetuum.Items, DefaultPropertyModifierReader, Init(), GetByDefinition()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), Perpetuum.RequestHandlers.Missions, HandleRequest(), foreach()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, ZoneClearWalls, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketTaxChange

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, EntityFactory(), Create(), if()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), if(), GetBeamDelay(), Perpetuum.Zones.Beams

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), switch(), CanUse(), PerpetuumException(), GenxyException()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Perpetuum.Wallets, Wallet(), OnCommited(), ToString(), GetBalance()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, GetEnumerator(), Contains(), LazyLookup()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), TrainingRewardBuilder(), Build(), Perpetuum.Zones.Training.Reward

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, MissionSpotUpdate, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository(), LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, CalculateValue(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated(), foreach()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, using(), ProductionRefine(), HandleRequest()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, ProductionSpawnCPRG, HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, if(), TechTreeGetLogs

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), ChangeModule()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, Perpetuum.Services.Sparks, SparkExtensionsReader, foreach(), GetAllBySparkID()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, Get(), IPresenceConfigurationReader, GetAll()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, if(), CreateFromRecord(), NotImplementedException(), PerpetuumException(), SparkTeleportRepository()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Artifact(), ToString(), Perpetuum.Zones.Artifacts, ToDictionary()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, foreach(), RobotSetup(), if(), Perpetuum.Robots

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, FiniteStateMachine, Perpetuum.StateMachines, ChangeState(), Update()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, Perpetuum.Deployers, PerpetuumException(), if(), CreateDeployableItem(), CanDeploy()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), UnlockedSpark(), Perpetuum.Services.Sparks, if()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), Build(), foreach(), Perpetuum.Units

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, GetBlockingHeight(), PlantRule(), CheckConsistency(), return(), ToString()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, Load(), CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, RobotTemplatesModule

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUpdateBody

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, using(), CorporationHangarLogClear, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, OnCloseClick(), InitializeComponent(), Perpetuum.AdminTool.Views, ExportScriptWindow()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), if(), GetNames(), for(), ToEnumerable()

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), if(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, if(), InterzonePresence(), OnPresenceExpired(), InterzoneRoamingPresence(), OnFlockRemoved()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, ITeleportStrategy, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, LoadExtensionCategories(), ExtensionCategoryList(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Perpetuum.Zones.NpcSystem.AI, GetHashCode(), Node(), CompareTo()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateList(), SendRobotTemplateList()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, RebuildSlots(), if(), LoadFromGenxy(), foreach(), PopulatePicks()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Enter(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, HandleRequest(), if(), CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, AddReader(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, CompositeArtifactReader()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, _converter(), Convert(), Perpetuum.Converters, DelegateConverter()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentRetrieve, HandleRequest(), using()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyFromStreamToArea(), CopyAreaToByteArray(), Perpetuum.Zones.Terrains

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, for(), Perpetuum.Zones.Terrains, if(), IsValidPosition()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionUpgradeFacility, using()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Gangs, if(), GangInfo()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, InsertArtifact(), TrainingZoneArtifactRepository, DeleteArtifact()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, randomQuantity(), ToDictionary(), GetHashCode(), ToString()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, ToDictionary(), RemoveFromContainer(), CreateTargetItem(), CheckGlobalLimit(), Perpetuum.Services.ItemShop

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, using(), HandleRequest(), ProductionCancel()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), SendReimburseInfo()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest(), using()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, Perpetuum.Modules, CalculateValue(), ApplyMiningAmountModifier(), TryGetMiningAmmoModifier(), AddProperty()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, using(), CorporationHangarFolderSectionCreate(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentTransfer

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, IsGroundTypeFilled(), PickRandom(), ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterRetreatAI(), ToHunterPatrolAI(), Enter()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, ToInactiveAI(), InactiveAI()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationForceInfo

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), foreach(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), MarketInsertStats, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), SetRobotTint, Perpetuum.RequestHandlers, HandleRequest()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, StandingList(), HandleRequest(), if()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, ItemScannerModule(), HandleOffensivePVPCheck(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules, ScanItems()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AcceptVisitor(), Perpetuum.Modules, AddProperty(), OnError(), OnAction()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), GetNews, HandleRequest(), Perpetuum.RequestHandlers

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Log(), CompositeLogger(), Perpetuum.Log.Loggers, foreach()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), builder(), Perpetuum.Builders, Build()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, CharacterSetAvatar, HandleRequest(), if()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, ChannelCreate(), HandleRequest(), Perpetuum.RequestHandlers.Channels, using()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionComponent(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine, Init(), ProductionDecalibration()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetAltitude(), GetValue(), Perpetuum.Zones.Terrains, IAltitudeLayer

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetOptionsByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateConfigMissionOptions(), GetFinishedAndLastMissions(), GenerateRandomMissionOptions()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, if(), GetLootItemBuilder(), RelicLoot(), RelicLootGenerator(), RelicLootItems()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, catch(), LogExceptions(), if()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, ToEnumerable(), Perpetuum.Data, return(), while()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, AffectOutpostStability(), if(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), HandleRequest(), EnableSelfTeleport(), Perpetuum.RequestHandlers

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarSetName, HandleRequest(), using()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine(), using(), HandleRequest()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), HandleRequest(), ZoneCopyGroundType(), Perpetuum.RequestHandlers

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, ToDictionary(), CharacterProfile

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceList

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, if(), return()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityDescription()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), Perpetuum, if(), return()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, LoadAccount(), HandleRequest(), SignInRequestHandler()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinStart(), HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, SelfDestructCountdownEffect

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ToDictionary(), ProductionItemInfo(), Perpetuum.Services.ProductionEngine

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses, if()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), AllianceGetMyInfo, Perpetuum.RequestHandlers

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, ItemDeployerHelper(), GetDeployerItemDefinition(), Perpetuum.Deployers

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), VolunteerCEORepository(), GetAll(), if()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), ToString(), Perpetuum.Services.EventServices.EventMessages

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), GetByLevel(), return(), if()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), CharacterForceDeselect(), Perpetuum.RequestHandlers.Characters

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, Perpetuum.Zones.PBS, ICorePumpHandler, TransferToConnections(), AddToDictionary()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), CreateSparkFromRecord(), Perpetuum.Services.Sparks, Get()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAll(), HandleRequest()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Perpetuum.Services.TechTree, Points()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, GetAllByPresence(), IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentConfig()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeDeleteChanges(), Perpetuum.AdminTool.Editing, StringEqualsNullSafe(), ComputeChanges()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, ArmorMaxProperty(), Perpetuum.Units.UnitProperties, OnAfterPropertyChanging()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, HandleRequest(), SetMaxUserCount(), Perpetuum.RequestHandlers

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, CalculateValue(), AddProperty()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), CheckAccess(), if(), ContainerAccessChecker()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, GetPlayerByCharacterId(), TryGetPlayer(), GetPrimaryLockedTileOrThrow(), if()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, Terrain, GetLayerByType(), GetMaterialLayer()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), SetWithAbsoluteExpiration(), return(), Set()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), foreach()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), Perpetuum.Zones.Locking, BuildPacket(), VisitLock()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), Perpetuum.RequestHandlers, ItemCount()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), if(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportToZoneObject

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), Robot, Perpetuum.Robots, GetOrThrow()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, DecorCategoryList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, EPBoost, Activate()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, AddIndustrialValue(), CompareTo(), return()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, HandleRequest(), ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateArmorByPercentage(), OnPropertyChanging(), CalculateValue()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), catch(), if(), foreach()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, catch(), foreach(), SetStatus(), if()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), OnBuild(), if(), ItemTemplate()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), IsHostile(), CombatDrone(), if()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), foreach(), ContainsZone(), GetZone()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Perpetuum.Host, if(), Stop()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, AnonymousDisposable(), _dispose()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfoFlushCache

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), for(), OnProcessReceivedRawData()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, SelectRandomFlockByPresence(), IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, if()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), ChangeSessionPassword(), Perpetuum.RequestHandlers.AdminTools

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry(), ToXml()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, ToXml(), GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), OnPropertyChanged(), catch(), TryAdd()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), ToSql(), Perpetuum.AdminTool.Editing

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), AddProperty(), if(), ExplosionRadiusProperty()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), GetCapacityInfo(), ToDictionary()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), Create(), AnonymousEnlistmentNotification(), _onRollback()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetCorporation(), SetContainer(), SetInvolvedCorporation(), SetItem()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, ToDictionary(), SparkExtension

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, BuildCommand(), AccountTransactionLogger

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeGetRegistrationInfo()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, NullArtifactGenerator, GenerateArtifacts()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, OnPropertyChanging(), Clear(), Perpetuum.EntityFramework, if()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeList()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), Remove(), Perpetuum, ToInsertString()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, CharacterCorporationHistory, HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetPassword()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, WriteHarvestLogToSql(), HarvestLogHandler(), foreach(), if()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, if(), SetupEffect(), CreateAndConfigureRcu()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Update(), Perpetuum.Services.RiftSystem

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), catch(), for(), Perpetuum.Services.MissionEngine

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, NextRoundProduction(), Perpetuum.Services.ProductionEngine, DoNextRound()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), GetNextPresence(), NotImplementedException(), NpcReinforcements()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeCancel()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, HandleRequest(), GetEnums

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, Perpetuum.RequestHandlers, PerpetuumException(), using(), HandleRequest()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), MassMailList, Perpetuum.RequestHandlers.Mails

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelListAll()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), Perpetuum.AdminTool.Entities, if(), BuildRoots()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, using(), Post()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, Build(), ProxyBuilder()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), RobotTemplateEditorEntity, Perpetuum.AdminTool.Templates

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, ZoneSwitchDegrade, HandleRequest()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawEntriesOnBitmap(), foreach(), if(), DrawAllTargetsOnZone()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, SocialFriendRequest, Perpetuum.RequestHandlers.Socials, HandleRequest(), switch()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, PinToString(), Roll()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction(), AddProperty()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, if(), foreach()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, ProductionRefineQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), Perpetuum.Log, ILogEventFormatter

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants(), foreach()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, if(), ConsumeAmmo(), Perpetuum.Zones.PBS, OnAction()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, HandleRequest(), Perpetuum.RequestHandlers

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, Perpetuum.Services.Trading, GetTradeInfo(), ItemTradeInfoBuilder, ToDictionary()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService, Update()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListRunning()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, HandleRequest(), ZoneSelfDestruct(), Perpetuum.RequestHandlers

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, GetTargets(), NoxEffect

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, UseItem(), IUsableItem

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest(), using(), HandleRequest_old(), Perpetuum.RequestHandlers.Extensions

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Perpetuum.Services.Weather, getWeatherState(), CreateUpdatePacket(), Update()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), foreach(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, GetCommandByText(), Perpetuum, Commands()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, CreateMessageToClient()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, public(), Perpetuum.AdminTool.NewItem, CloneExtendedData

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, MarketGetMyItems(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, GameTimeObserver(), OnNext()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, Perpetuum.Services.Daytime, GetCurrentDayTime(), IGameTimeService

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo(), if()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, HandleRequest(), MarketTaxLogList, Perpetuum.RequestHandlers.Markets

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), Perpetuum.Units, ICoreRecharger

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, BuildCommand(), EpForActivityLogger

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), Perpetuum.Services.ProductionEngine, ProductionDecalibration()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Compute(), Perpetuum.Robots.EquipmentSets

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), Log(), BufferedLogger(), Perpetuum.Log.Loggers

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, Perpetuum.Zones.Intrusion, SAPInfo(), ToString()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ToDictionary(), CorporationApplication(), ConvertTo()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, HandleRequest(), CharacterSettingsSet, Perpetuum.RequestHandlers.Characters

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), PseudoThreatManager(), foreach(), CleanExpiredThreats()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Update(), if(), Perpetuum.Timers, Reset()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDetails()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, ZoneEntityChangeState, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): Trade.cs, if(), foreach(), Trade(), TransferCredit()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), if(), SetStartCore(), DoSummon()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, AmmoProperty(), Perpetuum.Items.Ammos, CalculateValue()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, EnqueueAccount(), Perpetuum.Services.Relay

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, Perpetuum.Data, OnCommited(), catch(), if()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, Perpetuum.RequestHandlers, AllianceGetDefaults(), HandleRequest()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), ChannelGetMutedCharacters, Perpetuum.RequestHandlers.Channels

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet, HandleRequest()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries(), HandleRequest()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime, HandleRequest()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, ToDictionary(), AccountTransactionLogEvent()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, if(), MineralExtractor(), for(), MineralDistance()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply, HandleRequest()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Build(), Perpetuum.Builders

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, Remove(), QuadTreeItem()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), HighScore(), CreateHighScoreFromRecord(), SendHighScoreToPlayer()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), if(), Perpetuum.Services.Relay

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, NullLogger, Log()

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), for(), OnUpdating(), Perpetuum.Zones.Terrains

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): Effect.cs, OnRemoved(), Effect(), if(), foreach()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Perpetuum.Items.Extensions, PropertyModifierCollection(), Combine()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), if(), SendWelcomeMail(), SendMail()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, foreach(), GetResearchLevel(), if(), GetCalibrationDefault()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetReputation()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, WeightedCollection, GetRandom(), Perpetuum.Collections, Add()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, GetAll(), DeleteById(), CreateRobotFittingPresetFromRecord(), Get()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, DeleteById(), Perpetuum.Robots.Fitting

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), if(), GetDecalibration(), ProductionDataAccess()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), DoSelectNpcsFromPool(), if(), DoStrictDefinitionFlocks()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, MarketListFacilities(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, return(), if()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter(), HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach(), switch()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), if(), for(), DrawRamp()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), DeletePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, Perpetuum.AdminTool.Data, catch(), return()

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, if(), GetEpForNpc()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentList

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelRemoveBan()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketSetState()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), ILogger, Perpetuum.Log

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, Perpetuum.Items.Templates, OnBuild(), if(), foreach()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, CorporationMember, ToDictionary(), Perpetuum.Groups.Corporations

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, Perpetuum.Zones, foreach(), SendPackets()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, Perpetuum.Items.Templates, DeleteByID()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, ZonePBSTest, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), EffectModule(), SetupEffect(), OnApplyingEffect()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, PbsModule

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets, IsDefinitionMatching()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, Perpetuum.Items, InfoProperty(), CalculateValue()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Contains(), ToArea(), Position()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, Perpetuum.RequestHandlers.Characters, _characterFactory(), CreateNewCharacter(), HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, GetModifiers(), Perpetuum.Modules, Init(), if()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, ISelector, GetNext(), Perpetuum.Selectors

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), LoadPackageItemsAsync(), Perpetuum.AdminTool.Packages, LoadAllPackagesAsync()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), CorporationTransactionHistory, Perpetuum.RequestHandlers.Corporations

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), TotalOut(), OnIsLoadingChanged(), foreach()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, DefaultLogEventFormatter, Format(), Perpetuum.Log.Formatters, switch()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, Perpetuum.AdminTool.Entities, ParentOf(), ContainsOrEquals(), CategoryFlagsNode

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarClose()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary(), ISmartCreatureGroup

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, ToDictionary(), Perpetuum.Zones.PunchBags

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, CorporationAlias(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, ToDictionary(), SafeSpawnPoint, Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), IsPresenceInSpawningState(), Update(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Get(), ISessionManager, Perpetuum.Services.Sessions, Contains()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription(), ConvertTilesToList(), LoadEnvironmentSql()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetAveragePrices

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), ArgumentOutOfRangeException(), TimeoutException(), catch()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), Perpetuum.Services.TechTree, GetAvailablePoints(), UpdatePoints()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create(), IMineralNodeGeneratorFactory

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.40
Nodes (5): IState.cs, Exit(), Update(), AnonymousState(), Enter()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IntIDGenerator()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, CorporationAcceptApplication, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), catch(), Perpetuum.RequestHandlers, if()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, CharacterSetMoodMessage, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, Perpetuum.RequestHandlers.Sparks, using(), foreach(), HandleRequest()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), if(), NewItemRepository(), using()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, if(), AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), foreach()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateIsland, HandleRequest()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateGarder

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Dispose(), Perpetuum.Tests.Infrastructure

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, Node(), NormalRoamingPathFinder(), return(), if()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, HandleRequest(), RelayClose(), Perpetuum.RequestHandlers

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayOpen()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterListNpcDeath

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Factory(), Collect(), if(), Perpetuum.Services.ProductionEngine

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), CorporationInfo, Perpetuum.RequestHandlers.Corporations

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneDisplayMissionSpots()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList, HandleRequest()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionComponentsList()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, Perpetuum.RequestHandlers, HandleRequest(), GetCommands

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, FleeAI(), StartRetreatPath(), if(), foreach()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelSetMemberRole()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, HandleRequest(), ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader(), GetArtifacts()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff(), HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), WriteMiningLogToSql(), if(), foreach()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Perpetuum.Zones.Movements, Start(), Update()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), StripPartRefKeys(), Build(), Perpetuum.AdminTool.NewRobot

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, if(), TagHelper, Perpetuum.Units

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RequestHandlersModule

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, PBSDeployer(), Perpetuum.Zones.PBS, CreateDeployableItem()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, GetCharacterSocial(), ISocialService

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IRequest, IZoneRequest

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), GetResearchLevels()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, if(), LookUpContainerForMissionDeliverItems(), foreach(), DeliverMissionByTargetList()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Perpetuum.Items, Paint()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetMyInfo

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), GetCallStack(), Perpetuum

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, GetDictionary(), catch(), ICustomDictionary, Perpetuum

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportQueryWorldChannels

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): MappingException.cs, Open.Nat.Exceptions, if(), GetObjectData(), ArgumentNullException()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), GetExpiredVolunteers(), SendVolunteerStatusToMembers(), if()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, HandleRequest(), ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityInfo(), HandleRequest()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), UnitUpdatePacketBuilder(), Perpetuum.Units

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), SendOnlineStateToFriends(), Perpetuum.Services.Social

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), Remove(), LazyDictionary(), GetEnumerator()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditQueue(), ProcessCreditPayments(), if(), AccountCreditHandler()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), StandingHistory()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), Perpetuum.RequestHandlers.TechTree, using(), HandleRequest()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), SendInfoToCorporation(), Perpetuum.RequestHandlers.TechTree

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnCompleted(), OnNext(), OnDispose()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, Perpetuum.RequestHandlers, MineralScanResultList, HandleRequest()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), Perpetuum.Services.Sessions, HasFreeSlot()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, HandleRequest(), ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), ProductionServerInfo(), Perpetuum.RequestHandlers.Production

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, ProductionResearchQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), WriteLog(), if(), ReturnToHomePosition()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ChannelTypesModule

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, SentryTurretCombatAI(), Perpetuum.Zones.NpcSystem.AI, InitSelector()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, ZoneSetQueueLength, HandleRequest()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), Enter(), ToHomeAI()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), Update(), InitSelector()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets, PerpetuumException()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, ProductionForceEnd(), HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), OnGathererMaterial(), using(), foreach()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnAction(), OnRepair(), switch()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), if(), UpdateVisibility()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, SeasonModule, Load()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, ICombatLogSaver, Save()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), GiveExtensionPointsToAccounts(), InformAffectedCharacters(), foreach()

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DisplaySpots()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelKick()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, catch(), if(), FreeRoamingPathFinder(), Node()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), GetFromStructure(), GetWithItems(), if()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, BeamPacketBuilder(), Build()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, if(), ZoneEnvironmentHandler(), for(), CollectEnvironmentFromPosition()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Create(), Build(), foreach(), Perpetuum.Zones.Scanning.Results

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), GetEnumerator(), foreach(), if()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), OnAction(), GetProbability(), OnTargetScanned()

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), CorporationLogHistory, Perpetuum.RequestHandlers.Corporations

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension(), using()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): Turret.cs, if(), LockHostile(), IsHostile(), Turret()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Factory(), Perpetuum.Zones.Terrains, Update()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, ItemSupply(), foreach(), if(), GetSuppliedItem()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, HandleRequest(), CorporationApply(), Perpetuum.RequestHandlers.Corporations

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockKill

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockNew()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, Perpetuum.Services.ProductionEngine, GetDecalibration(), IProductionDataAccess

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SpecimenProcessingSAP(), SiegeItem(), SendProgressToPlayer(), if()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, Request, ZoneRequest()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), MailNewCount, Perpetuum.RequestHandlers.Mails

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, ITrainingRewardRepository, GetAllRewards()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), if()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), if(), using(), return()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, Perpetuum, ILoggerCache, LoggerCache()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, CanRefresh(), Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), RefreshAsync()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), Perpetuum.Items.Templates, Create(), OnBuild()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyHighScores()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, GetLineOfSight(), Perpetuum.Units

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.40
Nodes (5): Mill.cs, EndMassProduction(), foreach(), return(), if()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.40
Nodes (5): Behavior.cs, NeutralBehavior(), PassiveBehavior(), RemoteControlledDroneBehavior(), Behavior()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), ToInactiveAI(), WriteLog(), AttackHostile()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): Hostile.cs, if(), OnThreatUpdated(), Hostile()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), SetupEffect(), ApplyEffectToTargets()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), if(), NpcStateAnnouncer()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), if(), ReloadAsync()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), if(), return()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyWealthRow

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, AddScannedItem(), UnitScanner(), Visit()

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, BarrierInfo(), TerraformableAltitude(), CalculateBarrier()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), PersistentArtifactGenerator(), ArtifactSpawnRate()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, Perpetuum.AdminTool.Common, PresencePickItem

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), ExtensionResetCharacter(), if()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Update(), Perpetuum.Zones.NpcSystem.AI

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSCheckDeployment

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, IndustrialTarget(), if(), OnIndustrialValueUpdated()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, RepathToTarget(), HunterApproachAI(), if()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), WriteLog(), if()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), WriteLog(), RetreatCombatDroneAI()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, Perpetuum.Zones.NpcSystem.AI, NullAI()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), RandomSpawningExpiringPresence(), InitStateMachine()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, Perpetuum.Zones.NpcSystem.Presences, INotifyPresenceExpired

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): Chat.cs, Chat(), _chatLoggerFactory(), GetChatLogger()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateTeleportColumn, HandleRequest()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), Perpetuum.Accounting, GetProductInfos()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), foreach(), CustomDictionary()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), LogTransaction(), ItemDeployer()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), QuadTree(), if()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), LoadFromDb(), if()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, Perpetuum.RequestHandlers, if(), catch()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), ChassisBonusRow(), NewRobotRepository()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels, SendWelcomeMessageExitTutorial()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, NpcStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, ExcavatorModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), DynamicCalibrationProgram(), if()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), ProductionComponentCollector(), Visit()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), if()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), if(), OnPropertyChanged()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), ConvertFromString(), WriteEnvironmentToSql()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), OnValidate(), RobotInventoryTemplate()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Groups.Gangs

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), while(), if()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), if(), foreach()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), HandleRequest()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, UpdateUnitVisibility(), OnUnitVisibilityUpdated(), if()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Fix(), Perpetuum.EntityFramework, RandomIDGenerator

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), MobileWorldTeleport(), CheckDeploymentAndThrow()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), GetRobotInfo(), if()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), ProcessDecorator(), TimedProcess()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, while(), for(), if()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, IEventMessage, Perpetuum.Services.EventServices.EventMessages

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), Perpetuum.Items, AddError()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnAll(), SpawnRift()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), if(), Get()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), Equals(), IntRange()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), if(), Equals()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), catch(), Perpetuum.Tests.Integration.Infrastructure

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), GetTargetsByPosition(), OnEffectRemoved()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, RiftsModule, Load()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, PassiveBehavior()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), OnFlushing(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, TechTreeUnlock(), PerpetuumException(), if()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), if(), ApplyEffectModifiers()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, GetGangMembersCached(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), for(), RandomWalkableAroundPositionFinder()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, CheckDeploymentAndThrow(), if(), MobileStrongholdTeleport()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Log(), Info()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, RefreshAvailableMaterials(), if(), OnPropertyChanged()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), foreach(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), if(), foreach()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), EscortCombatDroneAI(), if()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), if(), SteamListAccounts()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, if(), EscortIndustrialDroneAI(), WriteLog()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, foreach(), RoamingState(), if()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMarketHealthView()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), GetOrAdd(), OnUpdated()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), if(), InDoubt()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SetAmmo(), SendAmmoUpdatePacketToPlayer()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), foreach(), ProductionDescription()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), EnvironmentalEffectHandler(), if()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, RawSqlChange(), BuildInsert(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, NPCCheckCondition

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), if(), catch()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), AddEffectModifier(), if()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), IsOnline(), GetByAccount()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), using()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), ForceGrowWall(), if()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), CorporationHandler(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, Perpetuum.Modules, AcceptVisitor(), OnAction()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, PBSReactor(), if(), AddReactorInfo()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, if()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), if(), CellCoord()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), Equals(), if()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, Perpetuum.Services.MarketEngine, MarketInfoService()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, if(), PerpetuumException(), ItemShopEntry()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), OnApplyingEffect(), SensorBoosterModule()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), CreateICSCoin(), Coin()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), if(), Equals()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, while(), LoadAllAsync()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), FindHostiles(), StationaryCombatAI()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), LockPacketBuilder(), VisitTerrainLock()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, if(), OnDebugLOS(), IsInLineOfSight()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), foreach(), RebuildAvailableFields()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, Find(), Perpetuum.Zones.Finders.PositionFinders, while()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), OnIsLoadingChanged(), foreach()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, AcceptVisitor(), Perpetuum.Zones.RemoteControl, if()

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, Perpetuum.RequestHandlers.Sparks, using(), HandleRequest()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), AddItemTradeInfo(), TradeItem()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Open.Nat.Upnp.Messages, Encode()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), Equals(), TechTreeNode()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), if(), while()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, GetHashCode(), Equals(), Perpetuum.Comparers

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, NullCoreRecharger, Perpetuum.Units, CoreRecharger

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageRepository(), while(), PackageUsageRow()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), ZoneMissionInProgress(), switch()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), if(), OnBalanceUpdating()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), foreach(), if()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Perpetuum.Zones.Movements, Update()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, PBSGetNetwork, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), DoConstruct(), CreateBeam()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationDescription

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), foreach(), ExtensionRemoveLevel()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Build(), Perpetuum.AdminTool.Editing

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Perpetuum.Zones.RemoteControl, Equals()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), OnChanged(), if()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationSetInfo

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), if(), GetGangMembers()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, GuardCombatDroneAI(), if(), ToAttackCombatDroneAI()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), if(), GetStandingServerEntityToPlayerHierarchy()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), if(), PerpetuumException()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), if(), OnPickAttributeClick()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, Perpetuum.Zones.Finders, IAreaFinder

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Sparks

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, using()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Build(), Perpetuum.Robots, foreach()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, PackageItemPickItem(), if(), foreach()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SendMessageToAll(), SeasonRepository()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), ReprocessSessionMember(), if()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2698 - "Entity (Community 2698)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (3): Open.Nat.Utils, WellKnownConstants.cs, WellKnownConstants.cs

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): ProtocolType.cs, ProtocolType.cs, Open.Nat.Enums

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2694 - "File (Community 2694)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2696 - "Entity (Community 2696)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2686 - "Entity (Community 2686)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2554 - "Entity (Community 2554)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs, ThreatType.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): SocialState.cs, Perpetuum.Services.Social, SocialState.cs

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs, TeleportDescriptionType.cs

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, GetAltitudeAsDouble(), AltitudeLayer()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, EffectType.cs, EffectType.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2614 - "Entity (Community 2614)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, Perpetuum.ExportedTypes, ExtensionNames.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, AccountUpdate(), if()

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, MobileTeleportDeployer(), return()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitStateFlags.cs, UnitStateFlags.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs, ArtifactReadMode.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): LockState.cs, Perpetuum.Zones.Locking, LockState.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2571 - "Entity (Community 2571)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, ArtifactScannerFactory(), foreach()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository, while()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, ResearchCostRow.cs, Perpetuum.AdminTool.NewItem

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2680 - "Entity (Community 2680)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, if(), EnergyTransfererModule()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AttributeFlags.cs, AttributeFlags.cs

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, AggregateFormula.cs, AggregateFormula.cs

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): MailType.cs, Perpetuum.Services.Mail, MailType.cs

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments, TransportAssignmentEvent.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageRecipient.cs, ServerMessageRecipient.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2627 - "Entity (Community 2627)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreePointType.cs, TechTreePointType.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, if(), GangUpdatePacketBuilder()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountState.cs, AccountState.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2633 - "Entity (Community 2633)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, Perpetuum.Groups.Alliances, AllianceRole.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddPresenceRowViewModel.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2646 - "Entity (Community 2646)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): Perpetuum.Reactive, ObservableExtensions.cs, ObservableExtensions.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, ConverterExtensions.cs, Perpetuum.Converters

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, foreach(), Perpetuum

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, MissionPayOutLogEntry(), foreach()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, IsStartingExtension(), CharacterDefaultExtensionHelper()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, TerrainControlFlags.cs, Perpetuum.Zones.Terrains

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, Perpetuum.Services.MissionEngine, MissionEnums.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs, Perpetuum.Accounting

### Community 2722 - "Entity (Community 2722)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, CheckRoamingConditions(), if()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

